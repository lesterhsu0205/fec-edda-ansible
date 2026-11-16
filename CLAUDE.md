# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 專案概述

FEC EDDA 的 CD playbook：從 JFrog 下載 golden image zip（`bs011.fec.assembly-<ver>.zip`），解壓到 `/opt/sw/linebank/`，依環境替換設定並以 systemd 啟停服務。

- 由 `../playbook-example`（can 系統）clone 而來，**寫法必須與範例一致**（task 命名、`lookup('vars', ...)` 動態取值、`include_role` 呼叫 collection 的方式）。新增功能前先看範例怎麼寫。
- 被部署的兩個專案：`../fec-edda`（Spring Boot，api / txn / batch）與 `../fec-edda-web`（React + nginx）。templates 皆源自這兩個 repo 的原檔。

## 常用指令

部署主機由 extra vars 決定：`site`（`tv`）、`env`（`stg` / `uat` / `prd`）、`host_name`（= inventory 的 group 名，如 `tvuat-fec-was01`）。

```bash
# 語法檢查（四支 playbook 都要過）
ansible-playbook -i localhost, --syntax-check -e site=tv -e env=uat -e host_name=x fec-was.yml

# 實際執行（安裝）
ansible-playbook -i inventories/tvuat/hosts fec-was.yml \
  -e site=tv -e env=uat -e host_name=tvuat-fec-was01 --vault-id prd-vault@prompt

# 只跑特定階段
ansible-playbook ... fec-was.yml --tags config
```

`lbtw.cid_utils` collection（`collections/requirements.yml`）**本機沒有**，其 tasks（`backup_mv.yml`、`download_deploy.yml`、`verify_hc.yml` 等）內部行為無法驗證，只能依範例用法推斷。

驗證 template / 變數時，寫一支 `hosts: localhost` 的暫存 playbook 載入同樣的 `vars_files`，用 `-e host_name=...` 渲染到 `/tmp`，再對 shell 產物跑 `bash -n`。

## 部署流程

| Playbook | 內容 |
|---|---|
| `fec-was-before.yml` | `loadbalancer`（unmount：建立 hc 開關檔 → 等 1 分鐘 → 驗證 hc 回 404）→ `systemd` stopped |
| `fec-was.yml` | role `fec`：`000__pretasks` → `100__backup` → `101__deploy` → `102__config` → `200__extra_tasks` |
| `fec-was-after.yml` | `systemd` started → `loadbalancer`（mount：移除開關檔 → 驗證 hc 回 200） |
| `fec-was-rollback.yml` | role `rollback`：從備份還原 package 目錄、nginx.conf、scripts |

`systemd_control=true` 才會啟停服務；`restart_only=true` 會跳過安裝 / rollback。

## 變數分層

`vars_files` 載入順序：`vars/global/all.yml`（`gv_*` 全域路徑、`gv_repo_url`）→ `vars/sys_common/fec.yml`（系統共通：路徑、帳號、package / module 定義）→ `vars/env/<site><env>/<site><env>-fec-was.yml`（環境別：版本、安裝旗標、各模組設定）→ `vars/vault/`（僅 `fec-was.yml`）。

## Package 與 Module（核心概念）

- **Package** = golden image 內的頂層目錄：`edda`（`fec-edda/`，含 api/txn/batch 共用的 `bin`、`config`、`lib`）、`edda_web`（`fec-edda-web/`）。**檔案層級操作**（log 目錄、backup、deploy chown、config、rollback）以 `package_list` 迴圈。
- **Module** = systemd 服務單位：`edda_api` / `edda_txn` / `edda_batch` / `edda_web`（`edda_web` 與 package 同名，安裝旗標共用）。**執行期操作**（service 檔、啟停、LB hc 驗證、`healthcheck.sh` 開關檔）以 `module_list` 迴圈。各 module 有 `_port`、`_service`、`_hc_file`、`_hc_url`。
- 命名一律以 `edda_` 開頭、不帶 `fec_` 前綴：package / module 變數名與值同名（`edda: "edda"`、`edda_api: "edda_api"`；web module 變數為 `edda_web_app`，避免與 package 變數撞名），衍生變數依值加後綴（package 的 `edda_dir`、`edda_owner`…；module 的 `edda_api_port`、`edda_api_config`…），系統層級路徑 / 版本為 `edda_ap_*`。`base/replace_config_<package>.yml` 與 `templates/<package>/` 亦依 package 值命名。
- 迴圈內以 `lookup('vars', package + '_dir')` 這類寫法拼出變數名；新增 package / module 時補齊對應後綴變數即可，task 不用改。
- **安裝旗標只在 env 檔維護 package 層級**：`edda_installation`、`edda_web_installation`（`{host: true}`）。fec-edda 三模組同版號同上同下，module 旗標（`edda_{api,txn,batch}_installation`）在 `fec.yml` 由 package 帶入；`edda_ap_installation`（任一 package 有裝）控制下載解壓與 daemon_reload；`scripts_installation` 跟隨它。統一判斷式：`lookup('vars', x + '_installation')[host_name]|default(false)|bool == true`。
- 衍生旗標必須用 Jinja dict 寫法 `"{{ { host_name: (...) } }}"`；YAML key 寫 `"{{ host_name }}":` 不會被 template。
- fec-edda-web 一定與 fec-edda-api 同機部署（nginx `proxy_pass` 寫死 `127.0.0.1:18643`）。

## LB 摘除機制

停機前先讓 LB 導走流量：`healthcheck.sh -action disable` 建立 `/opt/sw/linebank/hc/<module>.disabled`。

- api/txn/batch：`/actuator/health` 由 fec-edda 的 `LbSwitchHealthIndicator`（讀 `FEC_HC_DISABLED_FILE`，由 `start-*.sh` export）回報 `OUT_OF_SERVICE`，`application.yml` 的 `http-mapping` 對應為 **404**（`down` 維持 503）。
- web：nginx `location = /fec-edda/hc.html` 於開關檔存在時 `return 404`。
- 摘除用 404、故障用 503，與範例 playbook 一致。

## Templates 規則

- **註解必須忠實還原 `../fec-edda`、`../fec-edda-web` 原檔，不可自行添加。** 每個環境的渲染結果只能出現該環境自己的註解（uat/prd 不得出現 stg/dev 註解）。
- `start-*.sh.j2` 維持單一 `case ... {{ gv_env_name }})` 區塊，不寫成各環境一大段 if/else；與 bash `${#...}` 衝突處用行內 `{% raw %}`。
- `fec-edda-secrets.env.j2` 渲染為 `config/fec-edda-secrets.<env>.env`（0600），變數前綴 `edda_secret_prefix`（= 環境名大寫）。值來自 `vars/vault/<site><env>-fec-secrets.yml`，留空時 config 階段 assert 失敗。**真實機密不可以明碼提交**，需用 `ansible-vault encrypt_string --vault-id prd-vault@prompt`。
- batch 的 `instance_id` 依主機區分（`edda_batch_config.instance_id[host_name]`），須與 DB `batch_job_config.designated_instance` 一致。

## 權限

fec-edda 屬 `fecadmin:fec`、fec-edda-web 屬 `webadmin:web`，上層 `/opt/sw/linebank` 屬 fecadmin（755）。backup / deploy / config / rollback 因此以 root（`become: yes`、不設 `become_user`）執行，並在每個 `template` / `file` 明確指定 `owner` / `group`。

## Git

規範見 `.claude/rules/git-workflow.md`（該檔 scope 清單沿用前端專案；本 repo 慣用 `deploy`）。預設分支為 `master`。

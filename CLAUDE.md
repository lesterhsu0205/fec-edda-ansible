# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 專案概述

FEC EDDA 的 CD playbook：從 JFrog 依 module 下載 golden image zip（`bs011.fec.assembly-<ver>-<classifier>.zip`，classifier 見 `<module>_classifier`（`edda` / `web`），由 `../fec-edda` 的 `pom-assembly.xml` 產出），解壓到 `/opt/sw/linebank/release/<module 目錄>/<ver>/`，依環境替換設定並以 systemd 啟停服務。

- 以 `../linebank/ansible/playbook-example`（dss 系統，Windows）為範例，**寫法必須與範例一致**（task 命名、`lookup('vars', ...)` 動態取值、`include_role` 呼叫 collection 的方式）。新增功能前先看範例怎麼寫。範例呼叫的 `lbtw.cid_utils.win_commons` 在本 repo（Linux）一律改為 `lbtw.cid_utils.commons`，task 名與參數照抄。
- 被部署的兩個專案：`../fec-edda`（Spring Boot，api / txn / batch）與 `../fec-edda-web`（React + nginx）。templates 皆源自這兩個 repo 的原檔。

## 常用指令

部署主機由 extra vars 決定：`site`（`tv`）、`env`（`stg` / `uat` / `prd`）、`host_name`（= inventory 的 group 名，如 `tvuat-fec-was01`）。

```bash
# 語法檢查（四支 playbook 都要過）
ansible-playbook -i localhost, --syntax-check -e site=tv -e env=uat -e host_name=x fec-was.yml

# 實際執行（安裝）；版號由 jira 帶入 edda_ap_version，手動執行時以 -e 指定
ansible-playbook -i inventories/tvuat/hosts fec-was.yml \
  -e site=tv -e env=uat -e host_name=tvuat-fec-was01 -e edda_ap_version=0.0.1 --vault-id prd-vault@prompt

# 只跑特定階段
ansible-playbook ... fec-was.yml --tags config
```

`lbtw.cid_utils` collection 原始碼在 `../linebank/cidutil`，參數以各 task 檔開頭的 `# Parameters` 註解為準。Linux 用 `roles/commons`，**task 與參數名不同於 `win_commons`，不可照範例直譯**：junction → symlink（`first_deploy.yml` 的 `symlink_readme_path`、`backup_symlink.yml`、`replace_symlink.yml`、`rollback_symlink.yml`），`download_deploy.yml` 只收 `gd_image_url` / `gd_image_path` / `gd_image_dest_path` 且自己刪 zip、不清舊版本；`commons` 沒有 `rollback.yml`（改在 playbook 依 `.latest_backup` 分流）、沒有控制服務的 task（直接用 `systemd` 模組）。本機跑 playbook 時以 `ANSIBLE_COLLECTIONS_PATH` 指向一個 `ansible_collections/lbtw/cid_utils` → `../linebank/cidutil` 的連結目錄。

驗證 template / 變數時，寫一支 `hosts: localhost` 的暫存 playbook 載入同樣的 `vars_files`，用 `-e host_name=...` 渲染到 `/tmp`，再對 shell 產物跑 `bash -n`。

## 部署流程

| Playbook | 內容 |
|---|---|
| `fec-was-before.yml` | `fec_base` + `fec`×2（`install_step=before`，僅 `minimal_downtime` 時執行安裝前段）→ `loadbalancer`（unmount：建立 hc 開關檔 → 等 `pause_mins` 分鐘（prd 3、其餘 1）→ 驗證 hc 回 404）→ `systemd` stopped |
| `fec-was.yml` | `fec_base`（root：pretasks 建帳號與目錄 → `200__extratasks` 註冊 service）→ `fec`（edda，fecadmin）→ `fec`（edda_web，webadmin）：安裝前段（僅 `normal` 時）→ `103__symlink` |
| `fec-was-after.yml` | `systemd` started → `loadbalancer`（mount：移除開關檔 → 等 1 分鐘 → 驗證 hc 回 200） |
| `fec-was-rollback.yml` | `rollback`×2（各 module 以其 owner）：`.latest_backup` 為 `symlink` 時連結切回前一版（`.latest_symlink_path`），否則（同版號重佈）版本目錄從備份還原；nginx.conf、scripts 從備份還原 |

role `fec` / `rollback` 由 playbook 依 module 各呼叫一次（`vars: module`，`meta` 設 `allow_duplicates`），安裝旗標判斷放在 playbook 的 `when`。安裝前段 = `000__pretasks` → `100__backup` → `101__deploy` → `102__config`。`install_mode`（`fec.yml`，預設 `normal`）決定前段在 deploy（停機後）或 before（停機前，`-e install_mode=minimal_downtime`）執行；**rollback 與同版號重佈必須用 `normal`**。

## 超連結部署

```
/opt/sw/linebank/                                   # fecadmin
├── fec-edda -> release/fec-edda/<version>          # <module>_ln，fecadmin
├── web/                                            # webadmin
│   └── fec-edda-web -> release/fec-edda-web/<version>   # webadmin
└── release/                                        # fecadmin
    ├── fec-edda/<version>/                         # <module>_dir/<version>，fecadmin
    └── fec-edda-web/<version>/                     # webadmin
/opt/sw/nginx/html/fec-edda -> /opt/sw/linebank/web/fec-edda-web
```

- 每個 module 的 zip 直接解到自己的版本目錄（zip 內無頂層目錄）；config 寫入版本目錄，`103__symlink` 才切連結。
- templates、service 檔一律用 `<module>_ln`（執行期固定路徑），不可用 `<module>_dir`。
- 切連結要對連結所在目錄有寫入權限，`/opt/sw/linebank` 屬 fecadmin，所以 web 的連結放在 webadmin 的 `web/` 底下。
- `.latest_symlink_path` 在 `<module>_dir/`，`.latest_backup` 在 `<module>_backup_dir/`。
- nginx.conf（歸 edda_web）、`scripts/`（歸 edda）在版本目錄之外，不隨連結切換，定義於 `<module>_others`，仍走 `backup_mv` / `backup_mv_file` / `rollback_from_copy`；`minimal_downtime` 時它們在停機前就會被換掉。

`systemd_control=true` 才會啟停服務。

## 變數分層

`vars_files` 載入順序：`vars/global/all.yml`（`gv_*` 全域路徑、`gv_repo_url`）→ `vars/sys_common/fec.yml`（系統共通：路徑、帳號、module / service 定義）→ `vars/env/<site><env>/<site><env>-fec-was.yml`（環境別：版本、安裝旗標、各 service 設定）→ `vars/vault/`。四支 playbook 的 `vars_files` 一致（同範例）。`edda_ap_version` 不在 vars 檔，由 jira（或手動 `-e`）帶入。

## Module 與 Service（核心概念）

- **Module** = golden image 內的頂層目錄（與範例的 module 同義，部署單位）：`edda`（`fec-edda/`，含 api/txn/batch 共用的 `bin`、`config`、`lib`）、`edda_web`（`fec-edda-web/`）。**檔案層級操作**（backup、deploy、config、symlink、rollback）在 role `fec` / `rollback` 內以傳入的 `module` 處理；`fec_base` 建目錄時以 `module_list` 迴圈（`loop_var: module`）。
- **Service** = systemd 服務單位：`edda_api` / `edda_txn` / `edda_batch` / `edda_web`（`edda_web` 與 module 同名，安裝旗標共用）。**執行期操作**（service 檔、啟停、LB hc 驗證、`healthcheck.sh` 開關檔）以 `service_list` 迴圈（`loop_var: service`）。各 service 有 `_port`、`_service`（unit 檔名）、`_hc_file`、`_hc_url`。
- 命名一律以 `edda_` 開頭、不帶 `fec_` 前綴：module / service 變數名與值同名（`edda: "edda"`、`edda_api: "edda_api"`；web service 變數為 `edda_web_app`，避免與 module 變數撞名），衍生變數依值加後綴（module 的 `edda_dir`、`edda_ln`、`edda_owner`…；service 的 `edda_api_port`、`edda_api_config`…），系統層級路徑 / 版本為 `edda_ap_*`。`base/replace_config_<module>.yml` 與 `templates/<module>/` 亦依 module 值命名。
- 以 `lookup('vars', module + '_dir')` 這類寫法拼出變數名；新增 module / service 時補齊對應後綴變數即可，task 不用改。
- **安裝旗標只在 env 檔維護 module 層級**：`edda_installation`、`edda_web_installation`（`{host: true}`）。fec-edda 三個 service 同版號同上同下，service 旗標（`edda_{api,txn,batch}_installation`）在 `fec.yml` 由 module 帶入；`edda_ap_installation`（任一 module 有裝）控制 daemon_reload。統一判斷式：`lookup('vars', x + '_installation')[host_name]|default(false)|bool == true`。
- 衍生旗標必須用 Jinja dict 寫法 `"{{ { host_name: (...) } }}"`；YAML key 寫 `"{{ host_name }}":` 不會被 template。
- fec-edda-web 一定與 fec-edda-api 同機部署（nginx `proxy_pass` 寫死 `127.0.0.1:18643`）。

## LB 摘除機制

停機前先讓 LB 導走流量：`healthcheck.sh -action disable` 建立 `/opt/sw/linebank/hc/<service>.disabled`。

- api/txn/batch：`/actuator/health` 由 fec-edda 的 `LbSwitchHealthIndicator`（讀 `FEC_HC_DISABLED_FILE`，由 `start-*.sh` export）回報 `OUT_OF_SERVICE`，`application.yml` 的 `http-mapping` 對應為 **404**（`down` 維持 503）。
- web：nginx `location = /fec-edda/hc.html` 於開關檔存在時 `return 404`。
- 摘除用 404、故障用 503，與範例 playbook 一致。

## Templates 規則

- **註解必須忠實還原 `../fec-edda`、`../fec-edda-web` 原檔，不可自行添加。** 每個環境的渲染結果只能出現該環境自己的註解（uat/prd 不得出現 stg/dev 註解）。
- `start-*.sh.j2` 維持單一 `case ... {{ gv_env_name }})` 區塊，不寫成各環境一大段 if/else；與 bash `${#...}` 衝突處用行內 `{% raw %}`。
- `fec-edda-secrets.env.j2` 渲染為 `config/fec-edda-secrets.<env>.env`（0600），變數前綴 `edda_secret_prefix`（= 環境名大寫）。值來自 `vars/vault/<site><env>-fec-secrets.yml`，留空時 config 階段 assert 失敗。**真實機密不可以明碼提交**，需用 `ansible-vault encrypt_string --vault-id prd-vault@prompt`。
- batch 的 `instance_id` 依主機區分（`edda_batch_config.instance_id[host_name]`），須與 DB `batch_job_config.designated_instance` 一致。

## 權限

fec-edda 屬 `fecadmin:fec`、fec-edda-web 屬 `webadmin:web`，上層 `/opt/sw/linebank` 屬 fecadmin（755），`/opt/sw/nginx` 屬 webadmin。

- **root**（`become: yes`、不設 `become_user`）只做：建帳號、建立各 module 的目錄（建立時即指定 owner，`fec_base`）、service 檔與 daemon_reload、啟停服務、`healthcheck.sh`（sudo）。
- **其餘檔案操作**（role `fec` / `rollback` 的每個 block）以 `become_user: "{{ lookup('vars', module + '_owner').user }}"` 執行，檔案天生屬於該 module 的帳號，不事後 chown、template 不寫 `owner` / `group`。
- 從 SSH 帳號切成非 root 帳號時，目標機需支援 `setfacl`（或啟用 pipelining），否則 Ansible 暫存檔權限會失敗。

## Git

規範見 `.claude/rules/git-workflow.md`（該檔 scope 清單沿用前端專案；本 repo 慣用 `deploy`）。預設分支為 `master`。

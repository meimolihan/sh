# 数据持久化目录与全局变量速查

> 对应 SKILL.md 的 B 组（N05–N10）。扩展 mobufan.sh 时，**新增任何持久化文件或全局变量前先查本表**，避免与既有约定冲突。
>
> 数据来源：`mobufan.sh` v2.1.2 / 64,428 行（2026-12-27 扫描）。

---

## 一、数据持久化目录总览

脚本的持久化数据分 **三层**：

| 层级 | 位置 | 归属 | 是否脚本自有 |
|---|---|---|---|
| **L1 状态层** | `$HOME/.mobufan/` | 脚本自有配置与凭据 | ✅ 唯一权威来源 |
| **L2 用户 HOME 散件** | `$HOME/.mobufan_auto_update.*`、`$HOME/mobufan.sh` | 脚本安装/自更新产物 | ✅ 脚本自有 |
| **L3 系统配置** | `/etc/*`、`/usr/local/bin/*` | 操作系统与服务配置 | ❌ 他人所有，改动需谨慎 |

**核心原则（N06）**：脚本自有的配置与凭据**只能落在 L1**；L2 仅限安装与自更新产物；L3 属系统所有，改动前必须备份且走危险确认。

---

## 二、L1 状态层：`$HOME/.mobufan/`

### 2.1 目录本身

| 项 | 值 |
|---|---|
| 路径 | `${MF_STATE_DIR:-$HOME/.mobufan}` |
| 权限 | `700`（`mf_state_init()` 内 `chmod 700`） |
| 创建者 | `mf_state_init()`，首次使用自动创建 |
| 管理入口 | `m state`（菜单）/ `m state list\|path\|backup\|restore\|menu\|files`（CLI）/ 系统工具 75. 数据持久化文件管理 |
| 备份 | `m state backup` → `$HOME/.mobufan_state_backup_<YYYYmmdd_HHMMSS>.tar.gz` |
| 恢复 | `m state restore <包> [令牌]`，**高危**，需 `mf_confirm_danger` 输入主机名 |

### 2.2 状态文件清单（13 项）

| # | 文件 | 权限 | 格式 | 用途 | 读写函数 |
|---|---|---|---|---|---|
| 1 | `paths.conf` | 600 | `KEY=VALUE` | 全局路径配置 | `mf_paths_get/set/unset` |
| 2 | `gh_proxy.conf` | 600 | `前缀\|时间戳` | GitHub 加速地址缓存（TTL 1800s） | `mf_gh_proxy_init` |
| 3 | `gh_proxy_candidates.conf` | 600 | 每行一个前缀 + `#` 注释 | GitHub 加速候选清单（**唯一顺序来源**） | `mf_gh_candidates_load/save` |
| 4 | `ssh_connections` | 600 | `名称\|IP\|用户\|端口\|凭据` | SSH 连接表（每行一条） | `mf_ssh_connections_init`、`mf_ssh_conn_get_by_name/ip` |
| 5 | `ssh_keys/` | 700 | 私钥文件 | SSH 私钥目录（连接表第 5 字段指向此处） | `mf_ssh_connections_init` |
| 6 | `remote_rsync_tasks` | 600 | `名称\|本地\|远端\|路径\|端口\|选项\|认证\|凭据\|@conn:引用` | 远程 rsync 同步任务 | `mf_rsync_parse_task`、`mf_task_file_view/edit` |
| 7 | `local_rsync_tasks` | 600 | 同上（无远端字段） | 本地 rsync 同步任务 | `mf_task_file_view/edit` |
| 8 | `smb_targets` | 600 | `标签\|服务器IP` | SMB 挂载目标表（如 `win11\|192.168.1.10`） | `mf_smb_targets_init/edit` |
| 9 | `license` | 600 | 固定文本 `agreed` | 用户协议同意状态 | `CheckUserAgreement` |
| 10 | `trash.conf` | 600 | `TRASH_CMD="…"` + 注释头 | 回收站命令配置（被 `source` 加载） | 回收站配置初始化函数 |
| 11 | `known_hosts` | 600 | OpenSSH known_hosts 格式 | 独立主机密钥库 | `mf_ssh_known_hosts_init`、`mf_ssh_hostkey_policy` |
| 12 | `smbcredentials/` | 700 | 目录 | SMB 持久凭据目录 | SMB 挂载流程 |
| 13 | `smb_cred_<IP>` | 600 | `username=` / `password=` | 单台 SMB 临时凭据（IP 中的点替换为下划线） | `smb_cifs_cred_file` |

### 2.2.1 脱敏规则元数据（`MF_STATE_FILES_META`）

系统工具 75「数据持久化文件管理」以 `MF_STATE_FILES_META` 为单一来源，每项五段：`名称|期望权限|字段格式|用途|脱敏规则`。查看文件内容时由第 5 段驱动 `mf_state_files_masked_one`，不在函数内按文件名硬编码。

| 规则 | 含义 | 适用文件 |
|---|---|---|
| `none` | 明文显示 | `paths.conf`、`gh_proxy.conf`、`gh_proxy_candidates.conf`、`smb_targets`、`license`、`trash.conf` |
| `field:N` | 按 `\|` 分段，掩码第 N 段为 `******` | `ssh_connections`（`field:5`）、`remote_rsync_tasks` / `local_rsync_tasks`（`field:8`） |
| `password=` | 掩码以 `password=` 开头的行 | `smb_cred_<IP>` |
| `dir:deny` | 仅列目录项，禁止明文查看 | `ssh_keys/`、`smbcredentials/` |
| `head:N` | 仅显示前 N 行并提示总行数 | `known_hosts`（`head:30`） |

新增状态文件时须同步登记五段元数据，并优先复用上述规则。

### 2.3 状态层临时文件（运行时，不持久）

| 文件 | 用途 |
|---|---|
| `.paths.XXXXXX` | `paths.conf` 原子写入临时文件 |
| `.gh_candidates.XXXXXX` | 候选清单原子写入临时文件 |
| `.gh_proxy.XXXXXX` | 加速缓存原子写入临时文件 |

### 2.4 `paths.conf` 键位

| 键 | 默认值 | 用途 | 读写 |
|---|---|---|---|
| `BACKUP_ROOT` | `/mnt/backup` | 默认备份根目录 | `mf_backup_root()` / `mf_backup_root_set()` |
| `COMPOSE_ROOT` | `/vol1/1000/compose` | Docker Compose 项目根目录 | `mf_compose_root_resolve()` / `mf_compose_root_set()` |
| `INSTALL_MODE` | 空（未设置） | 应用市场安装模式：`run` 或 `compose`；空表示首次进入时询问 | `mf_install_mode_get()` / `mf_install_mode_set()` / `mf_install_mode_choose()` |

> 键名规范：`^[A-Z_][A-Z0-9_]*$`。**禁止整体覆盖文件**（N09）——必须用 `mf_paths_set/unset` 按键原子替换，否则会抹掉其它键。

> `INSTALL_MODE` 为**升级兼容键**：老版本安装的机器没有这个键，`mf_install_mode_get()` 返回空即视为「未配置」，首次进入应用市场时询问一次并写入，之后自动复用；非交互环境回落 `run`，行为与旧版一致（N84）。

### 2.5 各配置文件字段分隔符

| 文件 | 分隔符 | 字段含义 |
|---|---|---|
| `ssh_connections` | `\|` | 名称 \| IP \| 用户 \| 端口 \| 密码或密钥路径 |
| `smb_targets` | `\|` | 标签 \| 服务器 IP |
| `remote_rsync_tasks` / `local_rsync_tasks` | `\|` | 名称 \| 本地 \| 远端 \| 远端路径 \| 端口 \| 选项 \| 认证 \| 凭据 \|（可选）`@conn:名称` 引用 |
| `paths.conf` | `=` | KEY \| VALUE |
| `gh_proxy.conf` | `\|` | 加速前缀 \| Unix 时间戳 |
| `gh_proxy_candidates.conf` | 换行 | 每行一个前缀，`#` 后为注释 |

---

## 三、L2 用户 HOME 散件（脚本安装/自更新产物）

| 路径 | 用途 | 生命周期 |
|---|---|---|
| `$HOME/mobufan.sh` | **脚本本体**（安装位置） | 长期 |
| `$HOME/mobufan.sh.bak.*` | 脚本备份 | 由本轮开发流程产生，建议 `.gitignore` 忽略 |
| `$HOME/.mobufan_update.sh` | 自更新临时脚本 | 更新过程临时 |
| `$HOME/.mobufan_auto_update.sh` | **自动更新定时任务脚本**（cron 调用） | 长期 |
| `$HOME/.mobufan_auto_update.download` | 自更新下载的候选版本 | 临时 |
| `$HOME/.mobufan_auto_update.crosscheck` | 双源交叉校验副本 | 临时 |
| `$HOME/.mobufan_crosscheck.XXXXXX` | 双源校验临时文件 | 临时 |
| `$HOME/.mobufan_state_backup_<ts>.tar.gz` | 状态目录备份包 | 长期（手动生成） |
| `$HOME/.bashrc` / `.bash_profile` / `.profile` | 追加 `m` 命令别名 | 长期 |
| `$HOME/.zshrc` / `.zprofile` | 追加 `m` 命令别名 | 长期 |
| `$HOME/.bash_aliases` / `.zsh_aliases` | 追加 `m` 命令别名 | 长期 |
| `$HOME/.local/share/Trash/files` | 回收站文件区（`trash-put` 语义） | 长期 |

---

## 四、L3 系统配置（脚本会改写，需谨慎）

### 4.1 网络与系统

| 路径 | 用途 | 风险 |
|---|---|---|
| `/etc/hosts` | 静态解析 | 高 |
| `/etc/hostname` | 主机名 | 高 |
| `/etc/resolv.conf` | DNS | 高 |
| `/etc/fstab` | 挂载表（含 `.backup.<ts>` / `.bak.`） | **极高**（错则系统无法启动） |
| `/etc/default/grub` | 启动参数 | 高 |
| `/etc/default/locale` | 系统语言 | 中 |
| `/etc/environment` | 全局环境变量 | 高 |
| `/etc/gai.conf` | IPv6 地址选择 | 低 |
| `/etc/group` / `/etc/passwd` | 用户与组 | 高 |
| `/etc/crontab` + `/etc/cron.d/` | 定时任务 | 高 |
| `/etc/systemd/system/*.service` | systemd 单元（由脚本生成） | 高 |

### 4.2 容器与代理

| 路径 | 用途 |
|---|---|
| `/etc/docker/daemon.json`（含 `.bak`） | Docker 守护配置 |
| `/etc/apt/sources.list`、`/etc/apt/sources.list.d/docker.list` | 软件源 |
| `/etc/apt/apt.conf.d/99chinese` | 中文 locale 支持 |
| `/etc/apt/keyrings/docker-archive-keyring.gpg` | Docker 源签名密钥 |
| `/etc/dnf/dnf.conf`、`/etc/apk/repositories` | 软件源 |
| `/usr/local/bin/docker-compose`、`docker-compose-plugin` | Compose 二进制 |
| `/usr/bin/docker-compose`、`/usr/lib/docker/cli-plugins/docker-compose`、`/usr/libexec/docker/cli-plugins/docker-compose` | Compose 二进制（多路径探测） |
| `$HOME/.docker/cli-plugins/docker-compose` | Compose 插件（用户级） |

### 4.3 服务与应用配置

| 路径 | 用途 |
|---|---|
| `/etc/fail2ban/`（`jail.d/`、`filter.d/`、`action.d/`） | Fail2ban 防护规则（含 `nginx-cc.conf`） |
| `/etc/bililive-go/config.yml` | BiliBili 直播服务配置 |
| `/etc/init.d/cron`、`/etc/init.d/crond` | OpenRC cron 服务 |
| `/etc/environment` | 全局环境变量 |
| `/etc/cron.d/` | 定时任务片段 |
| `/etc/SuSE-release`、`/etc/alpine-release`、`/etc/arch-release`、`/etc/centos-release`、`/etc/debian_version` | 系统识别（只读） |

### 4.4 第三方应用目录

| 路径 | 用途 |
|---|---|
| `/opt/1panel/backup/system_snapshot` | 1Panel 系统快照 |
| `/opt/adguardhome/conf` / `work` | AdGuard Home 配置与工作区 |
| `/opt/app/backend/data` | 应用后端数据 |
| `/opt/jumpserver-installer` | JumpServer 安装器 |
| `/opt/nano/share/nano` | Nano 分享目录 |
| `/opt/openlist/data` | OpenList 数据 |
| `/opt/scripts` | 脚本目录 |
| `/opt/zbox/` | zBox 应用 |
| `/usr/local/apps/` | 本地应用 |
| `/usr/local/bin/{composer,install-php-extensions,k,m,yt-dlp}` | 安装的二进制 |
| `/usr/lib/lua/luci/{controller,model/cbi,view}` | OpenWrt LuCI 页面（filetransfer） |

### 4.5 备份目录约定

| 变量 | 默认值 | 用途 |
|---|---|---|
| `NGINX_OPS_BACKUP_DIR` | `/etc/nginx.backups` | Nginx 运维操作备份 |
| `NGINX_OPS_LAST_BACKUP` | 空 | 最近一次备份路径 |
| `BACKUP_ROOT`（paths.conf） | `/mnt/backup` | 全局默认备份根目录 |

---

## 五、全局变量清单

### 5.1 版本与常量（readonly / 顶层）

| 变量 | 值 | 用途 |
|---|---|---|
| `sh_v` | `2.1.2` | **脚本版本号**，只在第 2 行维护；`mf_version()` 与 `deploy_self()` 的 `version_ge()` 依赖它（N02） |
| `MF_EXIT_OK` | `0` | 成功 |
| `MF_EXIT_FAIL` | `1` | 失败 |
| `MF_EXIT_USAGE` | `2` | 用法错误 / 非交互无参 |
| `MF_EXIT_PERM` | `3` | 权限不足 / 授权拒绝 |
| `MF_EXIT_INTERRUPT` | `130` | 用户中断（Ctrl-C / EOF） |
| `MF_COMPOSE_ROOT_DEFAULT` | `/vol1/1000/compose` | Compose 项目根目录默认值 |

### 5.2 状态层路径变量（顶层）

| 变量 | 指向 | 用途 |
|---|---|---|
| `MF_STATE_DIR` | `${MF_STATE_DIR:-$HOME/.mobufan}` | **状态目录根**，可被环境变量覆盖（便于隔离测试） |
| `MF_BACKUP_PATHS_FILE` | `$MF_STATE_DIR/paths.conf` | 路径配置 |
| `MF_SSH_CONN_FILE` | `$MF_STATE_DIR/ssh_connections` | SSH 连接表 |
| `MF_SSH_KEY_DIR` | `$MF_STATE_DIR/ssh_keys` | SSH 私钥目录 |
| `MF_RSYNC_TASK_FILE` | `$MF_STATE_DIR/remote_rsync_tasks` | 远程同步任务 |
| `MF_SMB_TARGET_FILE` | `$MF_STATE_DIR/smb_targets` | SMB 目标表 |
| `MF_MOBUFAN_KNOWN_HOSTS` | `$MF_STATE_DIR/known_hosts` | 独立主机密钥库 |
| `TRASH_CONFIG_FILE` | `$MF_STATE_DIR/trash.conf` | 回收站配置 |
| `LOCAL_SYNC_CONFIG` | `$MF_STATE_DIR/local_rsync_tasks` | 本地同步任务（**函数内赋值，非顶层**） |

### 5.3 GitHub 加速层变量

| 变量 | 值 | 用途 |
|---|---|---|
| `gh_proxy` | 由 2A 选出 | **全局生效的加速前缀**，影响 78 处 `${gh_proxy}` 拼接 |
| `MF_GH_PROXY_CONF` | `$MF_STATE_DIR/gh_proxy.conf` | 缓存文件路径 |
| `MF_GH_PROXY_LIST` | `$MF_STATE_DIR/gh_proxy_candidates.conf` | 候选清单路径 |
| `MF_GH_PROXY_TTL` | `1800` | 缓存有效期（秒） |
| `MF_GH_PROXY_CANDIDATES` | 数组 | **候选顺序唯一来源**（由 `gh_proxy_candidates.conf` 加载） |
| `MF_UPDATE_GH_BACKUP_URL` | `${gh_proxy}raw.githubusercontent.com/…` | 自更新加速备源 |
| `MF_UPDATE_GH_BACKUP_DIRECT` | `https://raw.githubusercontent.com/…` | 自更新直连备源（镜像失效时兜底） |

### 5.4 交互选择结果（全局回填）

这些变量由选择器写入，供调用方读取：

| 变量 | 类型 | 写入方 | 含义 |
|---|---|---|---|
| `MF_CONN` | 数组 | `mf_ssh_conn_resolve` | `(名称 IP 用户 端口 凭据 认证方式)` |
| `MF_PICK_NAME` | 字符串 | `mf_conn_pick_defaults` | 选中连接名 |
| `MF_PICK_IP` | 字符串 | 同上 | 选中 IP |
| `MF_PICK_USER` | 字符串 | 同上 | 选中用户（默认 `root`） |
| `MF_PICK_PORT` | 字符串 | 同上 | 选中端口（默认 `22`） |
| `MF_PICK_SECRET` | 字符串 | 同上 | 选中凭据 |
| `MF_PICK_AUTH` | 字符串 | 同上 | 认证方式（password / key） |
| `MF_SYNC_OPTIONS` | 字符串 | `mf_pick_sync_mode` | 选中的 rsync 参数（如 `-avhz --progress`） |
| `MF_SAMBASHARE_CONN_CHOSEN` | 数值 | Samba 挂载流程 | `1` = 已选连接 |
| `MF_SAMBASHARE_CONN_USER/PASS/AUTH` | 字符串 | 同上 | 选中的 SMB 凭据 |

### 5.5 任务解析结果（全局回填）

`mf_rsync_parse_task` 解析单行任务后回填：

| 变量 | 含义 |
|---|---|
| `mf_task_name` | 任务名 |
| `mf_task_local` | 本地路径 |
| `mf_task_remote` | 远端主机 |
| `mf_task_remote_path` | 远端路径 |
| `mf_task_port` | 端口 |
| `mf_task_options` | rsync 选项 |
| `mf_task_auth` | 认证方式 |
| `mf_task_secret` | 凭据（解析出的实际密钥/密码） |
| `mf_task_ref` | `@conn:` 引用名 |

### 5.6 环境变量开关（外部可注入）

| 环境变量 | 默认 | 用途 | 优先级 |
|---|---|---|---|
| `MF_STATE_DIR` | `$HOME/.mobufan` | 状态目录根（隔离测试用） | 最高 |
| `MF_GH_PROXY` | 空 | **强制指定**加速前缀；设定后 2A/2B **都不自动切换** | 最高 |
| `MF_GH_PROXY_RESET` | 空 | `=1` 强制重探，跳过 30 分钟缓存 | 高 |
| `MF_DANGER_ACK` | 空 | 非交互高危授权令牌（须等于 `hostname -f`） | 高 |
| `MF_COMPOSE_ROOT` | 空 | 覆盖 Compose 根目录 | 中 |
| `MF_COMPOSE_ROOT_DEFAULT` | `/vol1/1000/compose` | 覆盖 Compose 默认根目录 | 中 |
| `MF_COMPOSE_LEGACY_PICKER` | 空 | `=1` 回退旧版 Compose 目录选择器（N03 的 legacy 开关） | 低 |
| `MF_STRICT_UPDATE` | 空 | `=1` 强制要求官方 `.sha256`，缺失即中止更新 | 中 |
| `MF_REMOTE_SHA256` | 空 | 远程脚本期望摘要（`url=hash;url=hash` 或单值兼容写法） | 中 |

### 5.7 颜色变量（由 `list_color_init()` 导出）

| 变量 | 用途 | 规范 |
|---|---|---|
| `gl_zi` | 菜单**主标题** | N58 |
| `gl_huang` | 菜单**子标题**、输入提示、路径高亮 | N58 |
| `gl_bufan` | 分隔线、菜单项**序号** | N46/N47 |
| `gl_bai` | 正文、菜单项文字 | N20 |
| `gl_lv` | 成功、推荐值 | N20 |
| `gl_hong` | 危险、错误 | N20 |
| `gl_hui` | 次要提示 | N20 |
| `gl_lan` | 信息类日志 | N21 |
| `gl_cheng` / `gl_tian` / `gl_qing` / `gl_ok` | 扩展色（橙/蓝/青/亮绿） | — |
| `reset` / `gl_reset` | 颜色复位 | — |

---

## 六、新增持久化文件 / 全局变量的决策流程

```
需要新增持久化数据？
  ├─ 是脚本自有配置/凭据
  │    └─→ 放入 $MF_STATE_DIR/（L1）
  │         ├─ 登记进 N07 文件清单
  │         ├─ 权限：目录 700 / 文件 600
  │         ├─ 原子写：mktemp + chmod + mv -f
  │         ├─ 接入 m state backup / restore（mf_state_backup 已整目录打包，新增文件自动包含）
  │         └─ 更新 mf_state_list 说明与 mf_usage
  │
  ├─ 是安装/自更新产物
  │    └─→ 放 $HOME/（L2），并在文档登记
  │
  └─ 是系统配置（/etc、/usr、/opt）
       └─→ 改动前必须：
            ├─ 备份到 .backup.<时间戳> 或 .bak
            ├─ 走危险确认（mf_confirm_danger）
            └─ 记录到本表 L3 清单
```

### 全局变量命名

| 类型 | 前缀 | 示例 |
|---|---|---|
| 状态层路径 | `MF_*_FILE` / `MF_*_DIR` | `MF_SSH_CONN_FILE`、`MF_SSH_KEY_DIR` |
| 退出码 | `MF_EXIT_*` | `MF_EXIT_PERM` |
| 加速层 | `MF_GH_*` | `MF_GH_PROXY_CONF` |
| 选择结果 | `MF_PICK_*` | `MF_PICK_IP` |
| 任务解析 | `mf_task_*` | `mf_task_remote` |
| 业务功能 | 沿用历史前缀 | `linux_*`、`docker_*`、`OpenClash_*` |

**新增全局变量必须**：① 前缀符合上表；② 默认值显式初始化；③ 注明写入方与读取方；④ 登记进本表。

---

## 七、已知遗留偏差（扩展时勿模仿）

> **2026-12-27 已完成收敛**，下表为收敛后的现状。收敛前共 7 类偏差。

| 项 | 收敛前 | 收敛后 | 处置方式 |
|---|---|---|---|
| 裸读 `/etc/os-release` | 10 处 | **0**（仅函数自身 + `get_os_info` 兼容 + rpm 查询） | 新增 `mf_os_field <字段>` 统一入口（N62） |
| 裸写 `EUID -ne 0` | 2 处 | **0** | 新增 `mf_is_root()` 轻量判断；**阻断式**检查仍用 `root_use`（N70） |
| `command -v` 重定向写法不一 | 74 处 | **0** | 统一 `command -v X &>/dev/null`（N49） |
| `date` 时间戳异形 | 13 处 | **0** | 统一 `date +%Y%m%d_%H%M%S`（N67） |
| `read` 缺 `-e` | 44 处 | **0** | 补 `-e`；含 `read -rp`、`read -n1 -rp` 紧凑写法（N41） |
| y/n 默认项小写 `n` | 10 处（应为 N） | **0** | 改为 `N`；判定分支本就是 `== "y" \|\| == "Y"`，**行为等价**（N44） |
| `LOCAL_SYNC_CONFIG` 函数内赋值 | 1 处 | **0** | 新增顶层 `MF_LOCAL_SYNC_CONFIG`，函数内保留兜底 |

### 刻意保留的例外（**不是偏差，勿"顺手修正"**）

| 项 | 位置 | 原因 |
|---|---|---|
| `date +%Y%m%d`（无时分秒） | `mf_harden_sshd` 的备份目录名 | 注释写明"同一天只备份一次"，按日归档是刻意设计 |
| `date +%Y%m%d`（无时分秒） | `ssh-keygen -C` 密钥注释 | 注释标识用途，与备份无关 |
| `Y/n` 显式默认 Yes（14 处） | DNS 检测、网卡选择、Docker 安装、默认链接下载等 | 配合 `${var:-$default}`、`[yY] \| ""` 实现**空输入=Yes**，与默认 N 语义相反 |
| `get_os_info` 内部裸读 os-release | 兼容旧调用点 | 保留供既有代码使用；新增代码改用 `mf_os_field` |
| `rpm -qf /etc/os-release` | `elrepo_install` | rpm 专用查询路径，`mf_os_field` 无法替代 |

### 新增的统一入口

```bash
# 读 os-release 指定字段（N62）
mf_os_field() {
    local field="${1:-PRETTY_NAME}" value=""
    [[ -r /etc/os-release ]] || return 1
    value=$(. /etc/os-release 2>/dev/null; printf '%s' "${!field:-}")
    [[ -n "$value" ]] || return 1
    printf '%s' "$value"
}

# 判断是否 root（非阻断式分支判断）（N70）
mf_is_root() {
    [[ "$EUID" -eq 0 ]]
}
```

`mf_os_field` 支持：`ID` / `ID_LIKE` / `NAME` / `VERSION_ID` / `VERSION_CODENAME` / `PRETTY_NAME`；字段不存在时返回空串并返回非零，不向 stderr 输出噪声。

> 扩展时新增代码必须遵循规范；既有调用点已收敛到位，**不得借扩展之名再大范围重构**（N03）。

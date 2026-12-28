---
name: mobufan-script-standards
description: "扩展或修改 mobufan.sh（服务器运维菜单脚本）时必须遵循的编码规范。覆盖文件结构、退出码、统一状态层 mf_state、命名约定、交互与非 TTY 守卫、菜单 UI 与颜色、y/n 确认提示、安全与凭据、GitHub 加速层 2A/2B、交付验证流程。用户提到 mobufan.sh、墨不凡脚本、脚本菜单扩展、新增子命令、新增菜单项、修改系统工具菜单时使用。"
---

# mobufan.sh 扩展规范

> 规范源文件：本目录 `skills/mobufan-script-standards/`（项目根目录下）。  
> `~/.workbuddy/skills/` 与项目 `.workbuddy/skills/` 下的同名副本为镜像，修改时以本目录为准。

目标脚本：`C:\Users\meimo\Downloads\sh\mobufan.sh`（单文件 Bash，65,304 行，`sh_v="2.2.4"`）。  
本技能是**修改该脚本时的强制约束**，不是风格建议。违反规范的改动会导致脚本在 fnOS / iStoreOS / PVE 上行为不一致或引入安全缺陷。

## 使用流程

1. 定位目标函数 → 判断属于哪一类规范
2. 按对应规范写新代码（**追加，不改写既有逻辑**）
3. 改前备份 → 改后出 diff → `bash -n` → 隔离 HOME 冒烟
4. 交付时给出修改清单 + 关键代码 + 验证结果 + 回滚命令 + 风险提示

## 规范索引

| 组 | 编号      | 主题                 |
| - | ------- | ------------------ |
| A | N01–N04 | 文件结构与版本            |
| B | N05–N10 | 常量与统一状态层           |
| C | N11–N13 | 命名与命令模式            |
| D | N14–N18 | 交互与非 TTY 守卫        |
| E | N19–N23 | 菜单 UI、颜色与日志        |
| F | N24–N30 | 安全、凭据与原子写          |
| G | N31–N36 | GitHub 加速层 2A / 2B |
| H | N37–N40 | 交付与验证流程            |
| I | N41–N45 | y/n 确认提示           |
| J | N46–N48 | 分隔线与菜单标题           |
| K | N49–N60 | 显示与输出规范            |
| L | N61–N72 | 功能与依赖规范            |
| M | N73–N74 | 既有统一能力（必须复用）       |
| N | N75–N76 | 菜单子面板与正文收尾分隔线 |
| O | N84–N90 | Docker Run / Compose 双模式 |

---

## A. 文件结构与版本

**N01** `#!/bin/bash`，LF 换行、UTF-8 中文输出，单文件自包含，不拆外部库。

**N02** 版本号只在第 2 行 `sh_v` 维护。`mf_version()` 与 `deploy_self()` 的 `version_ge()` 依赖它，防止旧副本覆盖新版本。改脚本时同步递增 `sh_v`。

**N03** 扩展采用**非侵入式追加**：新增独立函数块，不改写既有业务逻辑。确需替换既有实现时，保留 legacy 实现 + 环境开关（如 `linux_dd_xitong_legacy`、`MF_COMPOSE_LEGACY_PICKER`），保证可回退。

**N04** 末尾固定守卫，保证被 `source` 时不启动菜单：

```bash
if [[ "${BASH_SOURCE[0]}" == "$0" || -z "${BASH_SOURCE[0]}" ]]; then
    main "$@"
fi
```

## B. 常量与统一状态层

**N05** 退出码常量（readonly），按语义返回，不随意用 1：

```bash
readonly MF_EXIT_OK=0
readonly MF_EXIT_FAIL=1
readonly MF_EXIT_USAGE=2
readonly MF_EXIT_PERM=3
readonly MF_EXIT_INTERRUPT=130
```

**N06** 状态目录默认 `$HOME/.mobufan`（`MF_STATE_DIR` 可覆盖）。所有自有文件集中于此，**禁止再往 `$HOME` 根目录散落**。`mf_state_init()` 建目录并 `chmod 700`。

> 持久化分三层（L1 状态层 / L2 HOME 散件 / L3 系统配置），完整清单见 `reference/data-persistence-and-globals.md`。

**N07** 状态文件固定集合，新增文件必须登记进此集合：  
`paths.conf`、`gh_proxy.conf`、`gh_proxy_candidates.conf`、`ssh_connections`、`ssh_keys/`、`remote_rsync_tasks`、`local_rsync_tasks`、`smb_targets`、`license`、`trash.conf`、`known_hosts`、`smbcredentials/`、`smb_cred_<IP>`。

> 各文件的权限、格式（字段分隔符）、读写函数见 `reference/data-persistence-and-globals.md` 第 2 节。
**N08** 状态管理提供交互菜单 + CLI 双形态（`m state list | path | backup | restore | menu`，另有 `m state files | m 数据文件` 进入系统工具 75）。新增状态文件需同步到 `MF_STATE_FILES_META`、备份/恢复逻辑与帮助文本。

**N09** `paths.conf` 为 `KEY=VALUE`，键名 `^[A-Z_][A-Z0-9_]*$`；用 `mf_paths_get/set/unset` 按键读写，`mktemp` + `mv` 原子替换，**禁止整体覆盖**（曾因整体覆盖抹掉 `COMPOSE_ROOT`）。

**N10** Compose 根目录统一 `COMPOSE_ROOT`（默认 `MF_COMPOSE_ROOT_DEFAULT="/vol1/1000/compose"`）；所有预设目录走 `mf_compose_preset_dirs()` / `mf_compose_root_candidates()` / `mf_compose_dir_picker()`；首次配置展示 NAS 推荐目录。

## C. 命名与命令模式

**N11** 函数全小写下划线；新增公共函数统一 `mf_` 前缀（现有约 67 个）。历史 `linux_`(79)、`docker_`(163)、`OpenClash*`(14) 保持原风格不改名。

**N12** 菜单函数用 `*_menu` / `*_main`；无交互子命令在 `main()` case 中分发，或独立实现 `mf_<域>_cli()`。

**N13** 子命令给中文别名 + 英文别名，**必须检查不与已有分支冲突**（如 `状态管理` 避开 `状态*`）。参数透传用 `"${@:2}"` 或 `shift` 后 `"$@"`。

## D. 交互与非 TTY 守卫

**N14** 交互判定与无参守卫：

```bash
mf_is_interactive() { [[ -t 0 && -t 1 ]]; }
```

`mf_cli_guard` 在非 TTY 且无参数时打印用法并返回 `MF_EXIT_USAGE=2`。

**N15** `exit_animation` / `break_end` / `cancel_empty` / `cancel_return` 首行加 `mf_is_interactive || return 0`；非 TTY 时 `main()` 把 `clear` 覆写为 no-op（全脚本 507 处 `clear` 同时受益）。

**N16** 新增 `read` 必须带 EOF 兜底（`|| return 130` 或 `|| return 1`），菜单循环读输入后兜底非 TTY 退出，杜绝 EOF 死循环。

**N17** `safe_read()` 返回码语义固定：**0 成功、1 用户退出/EOF、2 校验失败**。调用方必须按码分支，不得忽略。

**N18** `CheckUserAgreement()`：非 TTY 跳过且不代写同意；交互时 `</dev/tty` 读，同意状态写 `$MF_STATE_DIR/license` 的 `agreed`。

## E. 菜单 UI、颜色与日志

**N19** 颜色只在 `list_color_init()` 导出 `gl_*`，**禁止硬编码 ANSI 转义**。

**N20** 颜色语义固定：

| 变量         | 用途                  |
| ---------- | ------------------- |
| `gl_zi`    | 菜单**主标题**           |
| `gl_huang` | 菜单**子标题**、输入提示、路径高亮 |
| `gl_bufan` | 分隔线、菜单项**序号**       |
| `gl_bai`   | 正文、菜单项文字            |
| `gl_lv`    | 成功、推荐值              |
| `gl_hong`  | 危险、错误               |
| `gl_hui`   | 次要提示                |
| `gl_lan`   | 信息类日志               |

**N21** 日志四函数，语义固定：

```bash
log_info "[信息]" gl_lan
log_ok   "[成功]" gl_lv
log_warn "[警告]" gl_huang
log_error "[错误]" gl_hong    # 写 stderr
```
**N22** 菜单交互循环结构：`>>> <名称>` + 分隔线 + `read -r -e -p` + 编号 case + `0` 返回 / `00 | 000 | 0000` 退出 / `*)` `handle_invalid_input` + 操作后 `break_end`。

**N23** 菜单编号：新增项排在末尾编号 +1，**显示行与 case 必须同步**。主菜单 1–16 + 66 + 00；系统工具 1–75（75 = 数据持久化文件管理）。新增功能菜单时同步更新 `mf_usage()` 与 `m h` 帮助。

**N23 补充（CLI 帮助与分发的双向对齐）**：`linux_m_info`（`m h` 帮助表）与 `main()` 的 `case` 必须双向一致，做到「帮助表出现的命令都有分发分支，公开别名都出现在帮助表」。内部入口（如 `local_rsync_run` / `remote_rsync_run` / `iptables_open`）在 `main()` 中注明「内部入口，不列入帮助」；新增 `m <别名>` 时同步补帮助行并保持列宽对齐（已落地参考：S1/T3 修复后 `CASE_NOT_IN_HELP = 0`）。

## F. 安全、凭据与原子写

**N24** 高危操作必须走 `mf_confirm_danger <label> <target> [token]`：

- 交互：需输入 `hostname -f` 全匹配
- 非交互：须 `MF_DANGER_ACK=<主机名>` 或 `--yes <主机名>`，否则返回 `MF_EXIT_PERM=3`
- 交互模式下**禁止** `--yes` 跳过确认
- **分层收编（S1 落地）**：不可逆执行点在轻量 y/N 之后、真正执行破坏性命令之前再加一层主机名令牌确认，覆盖 `mkfs.*` / `wipefs` / `dd` 清盘 / `parted mklabel`、`tar -xzvf -C /`、`sysupgrade -r`、`firstboot`、镜像恢复到物理磁盘；已有 `mf_dd_guard` 覆盖的主路径不重复叠加。清理类 `rm -rf` 与重启类 `shutdown/reboot` 保留轻量 y/n，不强制令牌确认
- 取消返回非 0（如 `130`）时不二次确认，按 N76 补收尾分隔线后直接退出（`|| { 分隔线; return 130; }` 或 `|| continue`）。
- 当前落地：10 处调用（原 2 处 + S1 新增 8 处），模板见 `reference/security-and-state.md` §4

**N25** root 权限检查 `EUID -ne 0` 返回 `MF_EXIT_PERM=3`。

**N26** 密码不进 argv：用 `SSHPASS` + `sshpass -e`，**禁止 `sshpass -p`**（全文应为 0 处）。SMB 临时凭据文件用 `umask 077` 创建，并挂 `INT/TERM/EXIT` trap 清理。

**N27** 主机密钥用独立 `$MF_STATE_DIR/known_hosts` + `mf_ssh_hostkey_policy()`（OpenSSH ≥ 7.6 用 `accept-new`，旧版退回 `ask`），**禁止 `StrictHostKeyChecking=no`**。注意：主机指纹变化会被拒绝连接，属预期行为。

**N28** `mf_run_remote` 仅允许 HTTPS：落 `mktemp` → 校验非空 → `bash -n` → 可选 `MF_REMOTE_SHA256` 校验 → 才执行；不跳过证书校验；退出清理临时文件。

**N29** `mf_guard_eval_args()` 阻断 shell 元字符进入 `eval`；命名数组赋值用 `mf_set_named_array()`。

**N30** 权限与原子写：目录 700、文件与凭据 600；敏感写入统一 `mktemp` + `chmod` + `mv -f`（脚本内 32 处 `mktemp` 是既有基线）。

## G. GitHub 加速层 2A / 2B

**N31** `gh_proxy_candidates.conf` 是**候选顺序的唯一来源**（首次自动生成，不覆盖用户已有文件），一行一个前缀，`#` 后为注释，由「系统工具 → 74. 管理 GitHub 加速链接」菜单管理。

**N32** 拼接约定 `"${gh_proxy}github.com/..."`，候选前缀**必须以 `https://` 结尾**。`MF_GH_PROXY` 手动指定优先级最高且不自动切换。

**N33** 2A 缓存 `gh_proxy.conf`（格式 `前缀|时间戳`，TTL 1800s），决策链：`MF_GH_PROXY` 手动指定 > 缓存命中 > 顺序探测 > 直连兜底 `https://`。`MF_GH_PROXY_RESET=1` 强制重探；只读命令 `-v|--version|-h|--help` 不探测、不写盘。

**N34** 探针固定为 `${prefix}raw.githubusercontent.com/kejilion/sh/main/beifen.sh`，连接超时 2s、总超时 5s。探针只判"可取到"，不测速。

**N35** 2B `mf_gh_download <url> <out>`：先归一化 URL，再按 `mf_gh_prefix_list` 逐个重试；成功仅更新内存 `gh_proxy`（不写盘），失败删除输出文件；`api.github.com`、releases 页面、非 GitHub 地址只直连一次。

**N36** 安全边界：

- `api.github.com` 与网页地址**不得**套内容镜像
- `git clone`（6 处：dify / new-api / ragflow / MoneyPrinterTurbo / umami / LangBot）不套 ghproxy，内容镜像不支持 Git smart HTTP；需加速走 git 专用镜像或网络层代理
- 自更新双源 sha256 交叉校验与直连兜底必须保留（fail-closed），重试链路不得绕过
- 可执行脚本与二进制优先保持直连或强校验

## H. 交付与验证流程

**N37** 改前备份：`cp -p mobufan.sh mobufan.sh.bak.YYYYMMDD_HHMMSS`。

**N38** 每次修改必出：diff 文件 + `bash -n` 语法检查 + 隔离 HOME 冒烟。

**N39** 固定回归基线（每次改动后全跑）：

| 检查                                   | 期望                       |
| ------------------------------------ | ------------------------ |
| `bash mobufan.sh --version`          | rc=0                     |
| `bash mobufan.sh -h`                 | rc=0                     |
| 无参非 TTY `bash mobufan.sh </dev/null` | rc=2                     |
| `bash mobufan.sh m h`                | rc=0                     |
| `bash mobufan.sh dd`（无授权）            | rc=3                     |
| `bash mobufan.sh state path`         | rc=0，输出 `$HOME/.mobufan` |
| 只读命令后 `$HOME/.mobufan` 是否被创建         | 不应创建                     |

**N40** 交付必须给出回滚命令与风险提示。测试中隔离 Git Bash 与 Linux 差异：软链语义、`sha256sum` 路径前缀（Windows 需 `POSIXLY_CORRECT=1`）、`chmod` 权限位。

## I. y/n 确认提示

**N41** 语法骨架，必须带 `-r`（防反斜杠转义）与 `-e`（readline 可编辑）；提示用 `$(echo -e "...")` 包裹以渲染颜色；禁止裸 `read -p`。

```bash
read -r -e -p "$(echo -e "${gl_bai}确定要重启服务器吗？ (${gl_lv}y${gl_bai}/${gl_hong}N${gl_bai}): ")" confirm
```

**N42** 颜色语义：`y` 用 `${gl_lv}`（绿=肯定），默认项 `N` 用 `${gl_hong}`（红=否定），正文 `${gl_bai}`，待插入变量/路径用 `${gl_huang}`。

**N43** 版式：问句用全角 `？` + 一个空格，再接选项块与冒号结尾。三选项扩展为 `(${gl_lv}y${gl_bai}/${gl_hong}N${gl_bai}/${gl_huang}0${gl_bai}返回)`。

**N44** 默认值与判定：**大写 `N` 表示默认项，回车即拒绝**；判定统一 `[[ "$var" =~ ^[Yy]$ ]]`（脚本主流写法 134 处），或 `case "$var" in [Yy]) … [Nn]) …`；回车与其他字符一律走 No 分支，**绝不把空输入当 Yes**。

**N45** 变量名用语义化小写下划线（`confirm` / `choice` / `create_dir` / `docker_choice`）；`0` 表示返回时必须在提示中显式列出。

> **当前脚本已知偏差**（实测基线，扩展时顺手对齐，勿扩大改动面）：y/n 提示的 `read` 缺 `-e` = 0、默认小写 `n` / `Y/n` = 0；裸 `[y/N]` 文本 2 处（L4539 删除提示、L28484 `log_warn` 日志）。

## J. 分隔线与菜单标题

**N46** 分隔线统一 48 个 `—`，前缀 `${gl_bufan}`、后缀 `${gl_bai}`；同屏多条必须完全一致。

```bash
echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
```

> 例外：主菜单 `mobufan_sh` ASCII 艺术区下的窄分隔线用 24 个 `—`（63893/63903/63911/63914），属刻意的窄屏适配，保留。

**N47** 菜单主标题块：

```bash
clear
echo -e "${gl_zi}>>> 菜单主标题${gl_bai}"
echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
echo -e "${gl_bufan}1.  ${gl_bai}菜单标题A       ${gl_bufan}2.  ${gl_bai}菜单标题B"
echo -e "${gl_bufan}3.  ${gl_bai}菜单标题C       ${gl_bufan}4.  ${gl_bai}菜单标题d"
echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
read -r -e -p "$(echo -e "${gl_bai}请输入你的选择: ")" xxxx
```

- `clear` 只在**独立一级菜单**函数开头执行；`while` 循环内的子面板不 `clear`
- 菜单项序号默认 `${gl_bufan}`，每行两列，列内空格对齐
- 末尾统一 `read -r -e -p "$(echo -e "${gl_bai}请输入你的选择: ")"`

**N48** 菜单子标题块（区别于主标题用 `${gl_huang}`，前面先空一行，**不加 `clear`**）：

```bash
echo -e ""
echo -e "${gl_huang}>>> 菜单子标题${gl_bai}"
echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
xxx  yyy
111 222
echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
read -r -e -p "$(echo -e "${gl_bai}请输入你的选择: ")" xxxx
```

> **序号颜色例外白名单**（全脚本 164 处刻意的语义区分，**不是笔误，勿统一成 `${gl_bufan}`**）：
>
> - `0`（返回上一级）用 `${gl_huang}`（119 处）
> - `00`（退出脚本）用 `${gl_hong}`（37 处）
> - `66` / `666`（脚本更新等特殊功能项）用 `${gl_lv}`（8 处）


## K. 显示与输出规范

**N49** 命令存在检查统一 `command -v X &>/dev/null`，**禁用 `which` / `type -p`**（脚本内 `command -v` 334 处，`which` 仅 2 处）。

```bash
if command -v docker &>/dev/null; then
    ...
fi
```

**N50** 列表表格统一用 `printf "%s%-Ns\t…"` 定宽格式化，列宽取自既有基线：20 / 12 / 10 / 8 / 6 / 15 / 18 / 25 / 30 / 40（对应 `%-20s` 60 次、`%-12s` 45 次、`%-10s` 37 次、`%-8s` 31 次）。

```bash
printf "%s%-20s\t%-8s\t%-12s%s\n" "$gl_hui" "程序名" "PID" "用户" "$reset"
```

**N51** awk 内着色必须用 `-v` 传颜色变量，**禁止在 awk 里拼 ANSI 转义**（脚本内 26 处统一此形态）。

```bash
awk -v green="$gl_lv" -v yellow="$gl_huang" -v gray="$gl_hui" -v white="$gl_bai" -v reset="$reset" '
BEGIN {FS=" "; OFS="\t"}
{ print green $1 reset, yellow $2 reset, white $3 reset }
'
```

**N52** 表格输出三段式：第 1 段 `${gl_hui}` 表头、第 2 段同宽 `----` 占位分隔行、第 3 段数据行逐列着色。

**N53** 需要终端对齐时用 `column_if_available()`（内部先探测 `command -v column`，不可用则回退 `cat`），**不直接裸调 `column`**。

**N54** 延时与动画一律用 `sleep_fractional <秒>`，**禁用裸 `sleep`**（兼容 busybox 无小数 sleep）。脚本内 147 处已统一，裸 `sleep` 仅剩 9 处。

**N55** 提示信息统一走 `log_info` / `log_ok` / `log_warn` / `log_error`（N21），**不手工 `echo` + 颜色拼提示**。现状：`log_info` 939、`log_error` 807、`log_ok` 599、`log_warn` 419。

**N56** 失败分支统一 `|| { log_error "…"; return N; }`，`N` 按语义取 1 / 2 / 127（脚本内 866 处统一此形态）。

**N57** 列表类函数命名 `list_beautify_<主题>`，并配套 `list_<主题>` 调用入口（脚本内 `list_beautify_*` 33 个、`list_*` 45 个已成体系）。

**N58** 菜单层级色固定：一级主标题 `${gl_zi}`（675 处）、二级子标题 `${gl_huang}`（206 处），**不得混用**。

**N59** 菜单输入变量名固定：一级 `choice`（291 处）、二级 `sub_choice`（73 处）。

**N60** 菜单项必须"显示即可达"：显示项与分发分支一一对应。采用动态循环或二级菜单分发的菜单，需保证每个显示出来的编号都有对应处理逻辑。

> 注：大菜单（≥10 项）中有 13 个走动态/二级分发，静态比对显示行与 case 会误报，**不要据此判定为 bug**。

## L. 功能与依赖规范

**N61** 软件包安装统一走 `mf_pkg_install <包名...>`，由其内部按 apt / yum / dnf / pacman / apk / zypper / opkg 分支，**禁止裸调各包管理器**。

```bash
mf_pkg_install curl wget unzip
```

**N62** 系统识别统一入口：**取字段用 `mf_os_field <字段>`，取展示名用 `get_os_info`**，**禁止裸读 `/etc/os-release`**。
```bash
distro_id=$(mf_os_field ID)              # ID / ID_LIKE / NAME / VERSION_ID / PRETTY_NAME
distro_pretty=$(mf_os_field PRETTY_NAME)  # 字段不存在时返回空串并返回非零
```
`mf_os_field` 已落地（读取 `/etc/os-release` 并用间接引用取字段，字段缺失时不向 stderr 输噪声）；`get_os_info` 保留供展示用，含 `/etc/redhat-release` → `/etc/issue` 回退。

**N63** 服务启停统一走 `mf_service_ctl <服务名> <动作> [额外参数...]`（已落地，76 处调用）：systemd 经既有 `systemctl()` 兼容层分流，OpenRC/Alpine 走 `rc-update` / `service`，最后回退 `/etc/init.d/`。新增服务启停不得裸写 `systemctl` / `service` / `/etc/init.d/`。
- 保留例外：封装与 `systemctl()` 兼容层内部、发行版 cron 安装分支、多服务名一次调用（如 `systemctl restart smbd nmbd`）、非服务实例操作（`daemon-reload` / `reset-failed` / `list-units` / `show`）、提示文本与 awk 字段。

**N64** 容器操作前先 `mf_docker_ready`（已落地，`command -v docker &>/dev/null && docker info &>/dev/null`，两者都通过才继续）；探测重定向统一用 `&>/dev/null`（不混用 `>/dev/null 2>&1`）。远程 SSH 命令字符串不套本机封装。

**N65** Compose 命令统一走 `mf_compose_cmd`（已落地）：优先 `docker compose`（v2），回退 `docker-compose`（v1），未安装返回 `1` 且不输出；**不在本机执行处硬编码单一二进制**。
```bash
"$(mf_compose_cmd)" up -d
# 需要显式错误提示时
local compose_cmd
if compose_cmd=$(mf_compose_cmd); then
    "$compose_cmd" down
else
    log_error "未找到 docker-compose 命令"
    return 1
fi
```
- 保留例外：`docker-compose` 安装/升级/版本探测段、生成给远程执行的脚本文本、文件名（`docker-compose.yml`）、包名与提示文本。

**N66** 下载统一加静默 + 超时：`wget -q` / `curl -fsSL` + `--connect-timeout` + `--max-time`；GitHub 来源优先走 `mf_gh_download`（N35）以获得故障转移能力。

```bash
curl -fsSL --connect-timeout 10 --max-time 90 -A "Mozilla/5.0" -o "$tmp" "$url"
```

> 现状：`wget -O` 54 处、裸 `wget` 17、裸 `curl` 12，**带完整超时的仅 6 处**，新增下载必须补齐。

**N67** 备份文件名时间戳统一 `date +%Y%m%d_%H%M%S`（下划线式）。

> 现状 14 处已用下划线式；另有 11 处 `%Y%m%d%H%M%S`、2 处 `%Y%m%d-%H%M%S`、2 处 `%Y%m%d`，新增备份统一用下划线式。

**N68** 备份相关变量统一 `backup_` 前缀：`backup_dir` / `backup_file` / `backup_path` / `backup_name` / `backup_url` / `backup_list` 等（脚本内 85 处已统一）。

**N69** 打包统一 `tar -czf`，解包统一 `tar -xzf`；zip 类用 `unzip`。**不使用** `tar -cvf` 等带冗余输出的形态。

**N70** root 权限判断分两种，**按用途选**：

| 用途 | 用法 | 行为 |
|---|---|---|
| **阻断式**（必须 root 才能继续） | `root_use` | 非 root 时打印标题 + 提示 + `break_end` + 返回上级菜单 + `return 1` |
| **分支式**（非 root 走 sudo 降级） | `mf_is_root` | 仅返回真假，不中断流程 |

```bash
root_use || return 1          # 阻断式

if ! mf_is_root; then         # 分支式（如"非 root 就用 sudo 写回"）
    sudo cp "$path" "$src" || return 1
fi
```
**禁止裸写 `EUID -ne 0`**（`mf_is_root` 已落地）。

**N71** 函数内所有临时变量用 `local` 声明，避免污染全局与函数间串值。无变量函数可不声明。

**N72** 权限位统一：目录 700、凭据 600、脚本 700/755、密钥 600。改权限前先 `stat -c %a` 判断现状，避免无谓重写。

## M. 既有统一能力（必须复用）

**N73** y/n 输入非法必须走 `handle_y_n`（统一提示 + 三段倒计时动画 + `return 2`），**禁止各函数自行 `echo` 报错**。脚本内已 76 处调用，是最成熟的统一守卫之一。

```bash
case "$choice" in
[Yy]) do_it ;;
[Nn]) log_info "已取消" ;;
*) handle_y_n ;;
esac
```

**N74** `list_beautify_*` 表格函数必须用 `{ … }` 包住输出块，内部四段式：① `printf` 表头 → ② `printf` 同宽分隔行 → ③ `awk` 数据着色 → ④ `column_if_available` 收尾。

```bash
list_beautify_example() {
    {
        printf "%s%-20s\t%-8s%s\n" "$gl_hui" "名称" "值" "$reset"
        printf "%s%-20s\t%-8s%s\n" "$gl_hui" "--------------------" "--------" "$reset"
        some_command | awk -v green="$gl_lv" -v reset="$reset" 'BEGIN{OFS="\t"}{print green $1 reset, $2}'
        column_if_available
    }
}
```

## N. 菜单子面板与正文收尾分隔线

**N75** 菜单分支若直接调用业务函数输出面板内容（列表、表格、状态提示或清理结果，无内层子标题），必须按「系统工具 → 74. 管理 GitHub 加速链接」的样式包裹：**空一行 → `${gl_huang}` 子标题 → 48 个 `—` 分隔线 → 内容 → 48 个 `—` 分隔线 → `break_end`**，**不加 `clear`**。

```bash
        1)
            echo -e ""
            echo -e "${gl_huang}>>> 状态文件清单与权限${gl_bai}"
            echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
            mf_state_files_list
            echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
            break_end
            ;;
        5)
            echo -e ""
            echo -e "${gl_huang}>>> 清理临时残留文件${gl_bai}"
            echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
            mf_state_files_clean_tmp
            echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
            break_end
            ;;
```

- 子标题色 `${gl_huang}`（N48）、分隔线 48 个 `—`（N46）、标题前空一行、结尾 `break_end`
- 适用于「查看/列举/说明/清理结果」类分支；**若业务函数内部自带 `${gl_huang}>>> …` 子标题或成对分隔线，应先从函数抽离，交由菜单分支统一包裹，禁止重复输出**（如 75 的 5 已把 `>>> 临时残留文件` 抽离）
- 函数内部已自带完整交互子标题的分支不重复添加开头包裹（如 75 的 2/3/4/6/7），但收尾仍受 N76 约束
- 非 TTY 降级路径只输出数据本身，不加子标题与分隔线（与 74 一致）
- 已落地参考：系统工具 74 的 `1/6/7`、75 的 `1/5/8`

**N76** 任何正文输出（`echo` / `printf` / `log_*` / 会产生输出的函数调用）之后，凡以 `break_end`（`操作完成` + `按任意键继续`）或自定义 `按任意键继续` 收尾，**最后一条正文与该收尾之间必须有一条 48 个 `—` 的 `${gl_bufan}` 分隔线**，禁止正文紧贴 `操作完成` / `按任意键继续`。

```bash
            log_ok "已清理 2 个临时残留文件"
            echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
            break_end
```

- 分隔线 48 个 `—`（N46），缩进与收尾语句一致
- 适用于交互菜单分支与普通工具函数；`break_end` / 自定义暂停函数**自身定义内部**不加
- 若被调用函数已在正常路径输出收尾分隔线（如 `mf_state_files_view` → `mf_state_files_masked_one`），调用处不重复补；其提前返回分支仍须补齐
- 非 TTY 降级路径不加分隔线
- 已落地：全脚本 182 处正文收尾分隔线（v2.1.8 起全量覆盖）

**暂停归属统一（N76 补充）**：菜单分支调用的业务函数内部**不放 `break_end`**，由调用方菜单分支统一在调用后补 `break_end`，保证同一菜单各选项写法一致；禁止「函数内暂停、调用处不暂停」与「调用处暂停、函数内也暂停」两种不一致形态。子菜单函数内各分支正文仍须按 N76 自带收尾分隔线。
- 已落地参考：`OpenClash_menu` 选项 4（v2.1.9 将 `OpenClash_install_core` 循环末尾的 `break_end` 移至菜单调用处，并将子菜单 `0` 分支由 `cancel_return; mobufan` 改为 `cancel_return "<上一级菜单名>"; return 0`，确保调用处 `break_end` 可达且导航回到上一级）

**子面板主动取消（N76 补充）**：选择类子面板输入 `0` / 空取消或 EOF 时，子函数返回专用取消码（如 `3` / `130`），调用方菜单分支直接 `continue` 返回上一级菜单，**不执行 `break_end`、不打印「操作完成 / 按任意键继续」**。错误输入（如无效编号）仍按 N76 补收尾分隔线后 `break_end`；正常路径若被调用函数已自带收尾分隔线则不重复补。
- **禁止主动取消分支写死 `return 0`**：`0` 表示业务成功，调用方按 N76 收尾会触发二次确认；取而代之应 `return 3`（主动取消）并透传返回码（`fn "$@" || return $?`）。注意区分：遵循「暂停归属统一」的子菜单 `0) cancel_return "<上一级菜单名>"; return 0` 属于合法形态（调用方依赖 `break_end` 可达），仅在选择类子面板/非自循环选择函数内统一改用 `return 3`
- 已落地参考：系统工具 75 选项 2（`mf_state_files_pick` → `mf_state_files_view` → `mf_state_files_menu`）、系统工具 73（`mf_backup_root_set`）、`mf_compose_dir_picker`（首次引导/自定义路径/临时选择/主菜单 0 返回）、`show_compose_commands_menu` 选项 25 的服务选择面板（去掉 `break_end` 直接 `continue`）
- **自循环子菜单**（自身含 `while :` 与「0. 返回」）的 `0` 分支同样 `return 3`，调用方分支**不补收尾分隔线、不调 `break_end`**，避免不可达代码；一次性选择子面板则在正常路径由调用方按 N76 收尾。已落地参考：系统工具 75 选项 3（`mf_state_files_paths_edit`）

**N77** 脚本内**禁止残留不存在的伪命令**（把真实命令用连字符拼成一个词，如 `docker-network-ls-cn`），此类行在运行时必然报 `command not found` 并打断菜单渲染。调用 Docker / 系统命令时一律写真实命令名；需要展示格式化列表时调用已有的 `list_beautify_*` 表格函数，而不是自造命令。
- 自检：扫描形如 `^[space]*[a-z]+(-[a-z0-9]+){2,}[space]*$` 的整行，除数组字面量元素（如 fail2ban jail 名）与真实外部命令（含连字符，如 `apt-get`、`fail2ban-client`、`docker-compose`）外应为空
- 已落地参考：`docker_network_manager`（v2.2.3 修复 `docker-network-ls-cn` → `list_beautify_docker_network`，并为「容器网络信息」补 N75 子标题 + 收尾分隔线）；全脚本其余同类行经逐条核验均为数组元素或真实命令，伪命令残留为 0

**N78** 只读探测类命令（`docker ps` / `docker network ls` / `docker inspect` 等）的 stderr 必须静默（`2>/dev/null`），避免 Docker daemon 未启动时把英文错误直接打到中文菜单界面上；已有的 `(无网络)` / `(无运行中容器)` 提示即为降级兜底。

**N79** 下载统一走 `mf_curl_download <输出文件> <url> [额外 curl 参数...]`，**禁止裸写 `curl ... 2>/dev/null`**（静默失败会让用户以为菜单卡死）：
- 必须带 `--connect-timeout` + `--max-time` + `--speed-time` + `--speed-limit`，低速时立刻中断并给出可读错误，而不是耗满 `--max-time` 无反馈
- 默认显示 `--progress-bar`；非交互环境（`mf_is_interactive` 为假）或 `MF_DL_QUIET=1` 时自动切 `--silent --show-error`
- 环境变量：`MF_DL_MAX_TIME`（默认 180）、`MF_DL_SPEED_TIME`（默认 30）、`MF_DL_SPEED_LIMIT`（默认 1024 B/s）、`MF_DL_QUIET`
- `mf_gh_download` 的两条分支（GitHub 加速池 / 非 GitHub 直连）均已改走该封装

**N80** 远程脚本统一走 `mf_run_remote "<https-url>" [参数...]`，其内部**必须有执行超时上限**，避免远程脚本是交互式 TUI 或内部死循环时把整个菜单无限期挂住：
- 下载前打印「正在下载远程脚本 + 地址」（`MF_REMOTE_PROMPT=0` 可跳过），避免长时间无反馈
- 执行用 `timeout --foreground --kill-after=10 "$MF_REMOTE_MAX_TIME"`，默认 1800s；`rc=124` 报「执行超时已中止」、`rc=137` 报「被强制终止」
- 仍保留 HTTPS 白名单（拒绝非 HTTPS）、空文件、`bash -n` 语法检查、sha256 校验四道闸门

**N81** 调用**交互式远程脚本**时必须传参关闭其内部交互（LinuxMirrors 系列用 `--lang zh --source <源> --use-intranet-source false --protocol https --install-latest true --pure-mode`），不得裸调用：裸调用会让脚本停在语言/镜像源/版本选择器上，在菜单中表现为「卡死」。脚本内同源 `main.sh` 的调用已采用该模式（`--pure-mode`），`docker.sh` 的调用此前遗漏。
- 需要保留交互时用环境变量显式开启（如 `MF_DOCKER_MIRROR_INTERACTIVE=1`），不允许默认走交互

**N82** GitHub 链接按用途分两类，**加速前缀只用于下载，展示链接一律直连**：

| 用途 | 判定 | 写法 |
|---|---|---|
| **下载**（脚本执行、文件拉取） | 目标含 `/raw/`、`releases/download`、`/archive/`、`.keys`，或由 `mf_gh_download` / `mf_run_remote` 处理 | 走 `${gh_proxy}` 加速前缀 |
| **浏览器打开**（官网介绍、项目地址、应用商店链接、给用户照抄的提示地址） | 变量最终被 `echo` 打印，或写入 `docker_url` / `app_url` / `panelurl` | **写死 `https://github.com/...`，不套 `${gh_proxy}`** |

- 原因：GitHub 加速站只转发文件下载路径，**代理前缀拼在仓库主页上会 403 或跳到落地页**，用户点「官网介绍」打不开
- 同时禁止把 `${gh_proxy}` 套在**非 GitHub 域名**（如 `gitee.com`）上——加速池只认 `github.com` / `raw.githubusercontent.com`，套错等于拼出一个无效 URL
- 归一化函数 `mf_gh_normalize_url` / `mf_gh_target_url` **内部必须保留 `${gh_proxy}`**，它们负责前缀剥离与重建，不是展示链接
- 已落地：应用市场 23 处 `docker_url` / `app_url` / `panelurl` 与 1 处 fail2ban 提示改为直连；4 处 `gitee.com` 下载去掉误套的加速前缀

**N83** 加速前缀拼接必须**剥掉目标 URL 自带的 `https://`**，否则会拼出 `https://gh.kejilion.pro/https://https://github.com/...`（双协议头，实测返回 403，而单协议头返回 200）：
- `mf_gh_target_url` 统一用 `"${prefix}${url#https://}"`
- `mf_gh_normalize_url` 同样用 `"${url#"$gh_proxy"}"` 反向剥离
- 自检：`mf_gh_target_url "https://github.com/o/r/releases/download/v/f.zip" "https://gh.kejilion.pro/https://"` 的结果中**不得出现两个 `https://`**

## O. Docker Run / Docker Compose 双模式

**N84** 应用市场支持两种安装模式，**首次进入时询问一次并持久化**，之后自动复用，不得每次重复询问：
- 持久化键：`INSTALL_MODE=run|compose`，写在 `paths.conf`（`mf_paths_set` / `mf_paths_get`）
- 模式选择函数 `mf_install_mode_choose` 的结果**写入全局 `MF_INSTALL_MODE`**，禁止用命令替换取值——`$(mf_install_mode_choose)` 会把交互提示吞进变量，用户看不到选择界面
- 非交互环境（`mf_is_interactive` 为假）必须回落 `run`，保持既有行为不变

**N85** Run 与 Compose 两个菜单必须**共用同一份应用清单与同一份编号映射**：
- 显示层统一走 `mf_panel_render_menu`（只渲染 124 项应用列表 + 收尾分隔线，**不渲染 `b`/`r`/`m`/`0`/`00`**，这些由各调用方自己补，避免重复行）
- 映射表 `MF_APP_INSTALLERS`（`"编号 安装函数名"` 数组）+ `mf_app_installer_by_number`，Compose 菜单据此复用全部 124 个应用
- `linux_panel`（Run）的 `case` 映射属于既有逻辑，**不得因 Compose 模式而改动**

**N86** Compose 模式的容器参数**通过拦截 `docker run` 捕获**，不得为每个应用手写一份 YAML：
- `mf_docker_capture_on` 用 `eval "docker() { mf_docker_intercept \"\$@\"; }"` 覆盖 `docker`；`run` 子命令只写参数文件不执行，其余子命令放行
- 参数**写入临时文件**而非全局数组：安装函数可能在子 shell 中执行，全局数组无法回传父 shell
- 支持**多次 `docker run`**：每次调用生成独立参数文件，按顺序记入 `MF_CAPTURE_FILES`，渲染成多个 Compose 服务
- `mf_docker_capture_off` 必须 `unset -f docker` 还原真实命令；`mf_capture_cleanup` 负责清理全部临时文件

**N87** 安装流程必须能**被捕获流程驱动**，不得进入交互菜单：
- `docker_app` / `docker_app_plus` 入口先判 `MF_COMPOSE_CAPTURE`，命中时走 `docker_app_capture_install` / `docker_app_plus_capture_install`（只做端口提示 + 调用 `docker_rum` / `docker_app_install`），**不进入管理菜单**
- 可转换性判定 `mf_app_compose_kind` 必须要求**同时**满足：① 安装函数走 `docker_app` 或 `docker_app_plus` 标准流程；② 其中含 `docker run`
- 只有第 ① 条成立才算可转换——自定义菜单的应用（如自建 `while` 循环的安装器）无法被捕获流程驱动，误判为可转换会在菜单里死循环

**N88** 应用元数据必须**从安装函数源码推导**，不得另建一份手工维护的对照表：
- `mf_app_meta` 用 `declare -f` 取函数源码，再按行提取 `local docker_name` / `docker_describe` / `docker_url` / `app_size`（面板类应用回退 `app_name` / `app_text` / `app_url`）
- 提取必须**按行匹配**（`grep -oE 'local key="[^"]*"'`），**禁止用 `[[ =~ ]]` 配 `.*`**——Bash 正则的 `.` 会跨行匹配，把后续多个 `local` 一起吞进变量
- `mf_compose_service_name` 统一规整服务名：小写、非字母数字与 `-_` 一律转 `-`

**N89** Compose YAML 渲染必须覆盖 docker run 的关键参数，且**服务名不得冲突**：
- 覆盖字段：镜像、容器名、主机名、重启策略、端口映射、卷、环境变量、标签、设备、`cap_add`、`security_opt`、额外主机、`shm_size`、`ulimit`、网络模式、用户、工作目录、入口点、内存/CPU 限制、特权模式
- `--link` 转成 `depends_on`；容器名与服务名同名时自动加后缀去重
- `--rm` 或交互式且非后台的运行属于**一次性任务容器**：渲染为 init 服务（`restart: "no"`、容器名用服务名），常驻服务用 `depends_on: {service: {condition: service_completed_successfully}}` 依赖它
- 渲染结果必须能被 YAML 解析器读取，且**无重复 `container_name`、无悬空 `depends_on`**

**N90** 不支持 Compose 的应用必须**明确告知并给出退路**，不得静默失败：
- `mf_app_compose_kind` 返回 `native`（应用原生自带 `docker-compose.yml`）→ 提示项目目录并可跳回原生菜单
- 返回 `no`（面板 / 远程脚本安装）→ 说明原因，并提供一键切换到 Docker Run 模式
- 两者都要在提示后回到应用市场，不阻塞主流程

## 扩展与既有代码的关系

N26 / N27 / N29 / N62 / N63 / N64 / N65 / N70 已收敛（`sshpass -p`、`StrictHostKeyChecking=no`、`eval`、裸读 `/etc/os-release`、`EUID -ne 0` 均为 0；服务管理、容器探测与 Compose 命令走统一封装），剩余裸调用均为 N63/N65 明列的保留例外。

**新增代码必须严格遵循；既有调用点逐步对齐，不得借扩展之名大范围重构既有逻辑**（受 N03 约束）。

---

## 快速自检清单

改动完成后逐条确认：

- [ ] `sh_v` 已递增（N02）
- [ ] 新增函数带 `mf_` 前缀（N11）
- [ ] 新增状态文件已登记进 N07 集合并接入备份/恢复（N07/N08）
- [ ] 新增 `read` 带 `-r -e -p` 与 EOF 兜底（N16/N41）
- [ ] y/n 提示格式、颜色、默认值、判定写法符合 I 组（N41–N45）
- [ ] y/n 输入非法分支走 `handle_y_n`（N73）
- [ ] 分隔线 48 个 `—`、主标题 `gl_zi`、子标题 `gl_huang`（J 组）
- [ ] 菜单子面板按 N75 包裹空行 + 子标题 + 上下分隔线，函数内不重复输出子标题
- [ ] 正文输出与 `break_end` / `按任意键继续` 之间有 48 个 `—` 收尾分隔线（N76）
- [ ] `break_end` 由菜单分支统一调用，被调用函数内部不暂停（N76 补充）
- [ ] 子面板 `0` / 空取消或 EOF 直接返回上一级菜单，不触发 `break_end`（N76 补充）
- [ ] 选择类子面板主动取消返回 `3`（不写死 `0`），调用方透传返回码（N76 补充）
- [ ] 自循环子菜单「0. 返回」`return 3`，调用方不补分隔线/ `break_end`（N76 补充）
- [ ] 无伪命令残留（连字符拼词的非真实命令），列表输出走 `list_beautify_*`（N77）
- [ ] 只读探测命令的 stderr 已静默，daemon 未启动时界面不出现英文错误（N78）
- [ ] 下载走 `mf_curl_download`，带进度条与低速中断保护，不裸写 `curl ... 2>/dev/null`（N79）
- [ ] 远程脚本走 `mf_run_remote`，有执行超时上限与下载提示（N80）
- [ ] 交互式远程脚本已传参关闭内部交互，不裸调用（N81）
- [ ] 展示用 GitHub 链接直连、下载链接才套加速前缀，非 GitHub 域名不套 `${gh_proxy}`（N82）
- [ ] 加速前缀拼接无双 `https://`（N83）
- [ ] 安装模式选择结果写全局 `MF_INSTALL_MODE`，不用命令替换取值（N84）
- [ ] Run / Compose 菜单共用 `mf_panel_render_menu` 与 `MF_APP_INSTALLERS`，Run 的 case 映射未改动（N85）
- [ ] `docker run` 捕获写临时文件，支持多次运行，用后 `unset -f docker` 并清理（N86）
- [ ] `docker_app` / `docker_app_plus` 在 `MF_COMPOSE_CAPTURE` 下只走安装路径，不进菜单（N87）
- [ ] 应用元数据按行提取，不用跨行正则；服务名统一规整（N88）
- [ ] 生成的 Compose YAML 可被解析，无重复 `container_name`、无悬空 `depends_on`（N89）
- [ ] `native` / `no` 类应用有明确提示与退路，不静默失败（N90）
- [ ] 菜单项序号用 `${gl_bufan}`，例外项走白名单（N47）
- [ ] 新增菜单项的显示行与 case 编号同步（N23）
- [ ] 新增 `m` 别名同步进 `linux_m_info` 帮助表，且 `main()` 无遗漏分发（N23 补充）
- [ ] 不可逆执行点（格式化/清盘/系统覆盖恢复/重置）在破坏性命令前加 `mf_confirm_danger`，取消不二次确认（N24）
- [ ] 菜单变量名用 `choice` / `sub_choice`（N59）
- [ ] 命令检查用 `command -v X &>/dev/null`（N49）
- [ ] 包安装走 `mf_pkg_install`（N61）
- [ ] 系统字段识别走 `mf_os_field`，展示名走 `get_os_info`（N62）
- [ ] 服务启停走 `mf_service_ctl <名称> <动作>`，不裸写 `systemctl` / `service` / `/etc/init.d/`（N63）
- [ ] 容器操作前置探测用 `mf_docker_ready`（N64）
- [ ] Compose 命令走 `"$(mf_compose_cmd)" <子命令>`，不硬编码 v1/v2（N65）
- [ ] 容器操作前先 `command -v docker && docker info`（N64）
- [ ] 下载加静默 + 超时，GitHub 来源走 `mf_gh_download`（N66）
- [ ] 备份时间戳用 `date +%Y%m%d_%H%M%S`（N67）
- [ ] root 检查走 `root_use`（N70）
- [ ] 延时用 `sleep_fractional` 而非裸 `sleep`（N54）
- [ ] 提示走 `log_*` 函数而非手工 echo 拼色（N55/N56）
- [ ] 表格用 printf 定宽 + awk `-v` 传色（N50/N51）
- [ ] 敏感文件用 `mktemp` + `chmod` + `mv -f`（N30）
- [ ] 未引入 `sshpass -p` / `StrictHostKeyChecking=no`（N26/N27）
- [ ] 备份已生成、diff 已出、`bash -n` 通过（N37/N38）
- [ ] N39 七项回归基线全部通过
- [ ] 交付文本含修改清单 / 关键代码 / 验证结果 / 回滚命令 / 风险提示（N40）

## 参考文件

- `reference/ui-patterns.md` —— 菜单、颜色、日志、提示语的可直接粘贴代码模板
- `reference/security-and-state.md` —— 状态层、凭据、原子写、危险确认、GitHub 加速的可直接粘贴代码模板
- `reference/data-persistence-and-globals.md` —— **数据持久化目录与全局变量速查**（三层路径、13 个状态文件、字段格式、全局变量与开关、新增决策流程）

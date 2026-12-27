# 安全、状态层与加速层代码模板（可直接粘贴）

> 对应 SKILL.md 的 B 组（状态层）、F 组（安全与原子写）、G 组（GitHub 加速）。

## 1. 状态层骨架（N06/N07）

```bash
# ===== 统一状态配置层 =====
# 所有自有状态文件集中在 $HOME/.mobufan/
MF_STATE_DIR="${MF_STATE_DIR:-$HOME/.mobufan}"

mf_state_dir() {
    printf '%s' "$MF_STATE_DIR"
}

mf_state_init() {
    local dir="$MF_STATE_DIR"
    [[ -d "$dir" ]] || mkdir -p "$dir" 2>/dev/null || { printf '%s\n' "无法创建状态目录: $dir" >&2; return 1; }
    chmod 700 "$dir" 2>/dev/null
    return 0
}
```

状态文件全局引用（**不再使用 `$HOME` 根目录路径**）：
```bash
MF_BACKUP_PATHS_FILE="$MF_STATE_DIR/paths.conf"
MF_SSH_CONN_FILE="$MF_STATE_DIR/ssh_connections"
MF_SSH_KEY_DIR="$MF_STATE_DIR/ssh_keys"
MF_RSYNC_TASK_FILE="$MF_STATE_DIR/remote_rsync_tasks"
MF_LOCAL_SYNC_CONFIG="$MF_STATE_DIR/local_rsync_tasks"
MF_SMB_TARGET_FILE="$MF_STATE_DIR/smb_targets"
MF_MOBUFAN_KNOWN_HOSTS="$MF_STATE_DIR/known_hosts"
TRASH_CONFIG_FILE="$MF_STATE_DIR/trash.conf"
```

## 2. paths.conf 按键读写（N09）

```bash
mf_paths_get() {
    local key="$1" default="${2:-}"
    [[ -r "$MF_BACKUP_PATHS_FILE" ]] || { printf '%s' "$default"; return 0; }
    local line
    line=$(grep -E "^${key}=" "$MF_BACKUP_PATHS_FILE" 2>/dev/null | tail -n1)
    if [[ -z "$line" ]]; then
        printf '%s' "$default"
    else
        printf '%s' "${line#*=}"
    fi
}

mf_paths_set() {
    local key="$1" value="$2"
    [[ "$key" =~ ^[A-Z_][A-Z0-9_]*$ ]] || { log_error "非法键名: $key"; return 1; }
    mf_state_init || return 1
    local tmp
    tmp=$(mktemp "$MF_STATE_DIR/.paths.XXXXXX") || return 1
    if [[ -r "$MF_BACKUP_PATHS_FILE" ]]; then
        grep -vE "^${key}=" "$MF_BACKUP_PATHS_FILE" > "$tmp" 2>/dev/null || true
    fi
    printf '%s=%s\n' "$key" "$value" >> "$tmp"
    chmod 600 "$tmp" 2>/dev/null
    mv -f "$tmp" "$MF_BACKUP_PATHS_FILE" || { rm -f "$tmp"; return 1; }
    return 0
}

mf_paths_unset() {
    local key="$1"
    [[ "$key" =~ ^[A-Z_][A-Z0-9_]*$ ]] || return 1
    [[ -r "$MF_BACKUP_PATHS_FILE" ]] || return 0
    local tmp
    tmp=$(mktemp "$MF_STATE_DIR/.paths.XXXXXX") || return 1
    grep -vE "^${key}=" "$MF_BACKUP_PATHS_FILE" > "$tmp" 2>/dev/null || true
    chmod 600 "$tmp" 2>/dev/null
    mv -f "$tmp" "$MF_BACKUP_PATHS_FILE" || { rm -f "$tmp"; return 1; }
    return 0
}
```

**禁止**整体覆盖 `paths.conf`（会抹掉其他键）。

## 3. 原子写通用模板（N30）

```bash
mf_write_atomic() {
    local target="$1" mode="${2:-600}"
    local tmp
    tmp=$(mktemp "${target}.XXXXXX") || return 1
    cat > "$tmp" || { rm -f "$tmp"; return 1; }
    chmod "$mode" "$tmp" 2>/dev/null
    mv -f "$tmp" "$target" || { rm -f "$tmp"; return 1; }
    return 0
}
```

目录创建统一 700，凭据文件统一 600。

## 4. 危险操作二次确认（N24）

```bash
mf_confirm_danger() {
    local label="$1" target="$2" token="${3:-}"
    [[ -n "$label" && -n "$target" ]] || { log_error "危险确认参数不完整"; return 2; }
    if ! command -v hostname &>/dev/null; then
        log_error "缺少 hostname 命令，无法校验目标主机，已取消"
        return 1
    fi
    local current_host
    current_host=$(hostname -f 2>/dev/null || hostname)
    [[ -n "$current_host" ]] || { log_error "无法获取主机名，已取消"; return 1; }

    if ! mf_is_interactive; then
        local ack="${token:-${MF_DANGER_ACK:-}}"
        if [[ -z "$ack" || "$ack" != "$current_host" ]]; then
            log_error "非交互环境拒绝高危操作: ${label}"
            log_error "必须显式授权: m dd --yes ${current_host} 或 MF_DANGER_ACK=${current_host}"
            return 3
        fi
        log_warn "已通过显式授权执行高危操作: ${label} -> ${target}"
        return 0
    fi

    [[ -n "$token" ]] && { log_error "交互模式不允许 --yes 跳过确认"; return 2; }
    echo -e "${gl_hong}⚠ 高危操作确认${gl_bai}"
    echo -e "${gl_bai}操作: ${gl_huang}${label}${gl_bai}"
    echo -e "${gl_bai}目标: ${gl_huang}${target}${gl_bai}"
    echo -e "${gl_bai}本机: ${gl_huang}${current_host}${gl_bai}"
    echo -e "${gl_hong}此操作不可逆，可能导致数据永久丢失与主机失联！${gl_bai}"
    local input
    read -r -e -p "$(echo -e "${gl_bai}请输入当前主机名 ${gl_huang}${current_host}${gl_bai} 确认，输入 ${gl_huang}q${gl_bai} 或回车取消: ")" input || return 130
    if [[ -z "$input" || "$input" == "q" || "$input" == "Q" ]]; then
        log_info "已取消"
        return 1
    fi
    [[ "$input" == "$current_host" ]] || { log_error "输入不匹配，已取消"; return 1; }
    return 0
}
```

包装既有危险函数（保留 legacy 实现）：
```bash
linux_dd_xitong_legacy() {
    # 原实现
}

linux_dd_xitong() {
    local token=""
    [[ "${1:-}" == "--yes" ]] && { token="${2:-}"; shift 2; }
    mf_dd_guard "$token" || return $?
    linux_dd_xitong_legacy "$@"
}
```
`main()` 中参数透传注意用 `"${@:2}"`（不是 `"$@"`），否则会把 `dd` 一并透传。

### 4.1 分层收编与取消写法（S1 落地）

高危确认按「不可逆程度」分层，不把全部 `rm -rf` / `shutdown` 统一加令牌：

| 层级 | 命令范围 | 要求 |
| --- | --- | --- |
| 令牌层（`mf_confirm_danger`） | `mkfs.*`、`wipefs`、`dd` 清盘、`parted mklabel`、`tar -xzvf -C /`、`sysupgrade -r`、`firstboot`、镜像恢复到物理磁盘 | 在原轻量 y/N 之后、破坏性命令之前再要一次 `hostname -f` 全匹配；已有 `mf_dd_guard` 覆盖的主路径不重复叠加 |
| 轻量层（y/N） | 清理类 `rm -rf`、`shutdown` / `reboot` / `poweroff`、`chmod -R` | 保留既有 y/N，不强制主机名令牌 |

取消时返回非 0 并按 N76 补收尾分隔线，**不二次确认**：

```bash
mf_confirm_danger "格式化分区（不可逆）" "/dev/$PARTITION -> $FS_TYPE" || {
    echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
    return 130
}
# 循环内直接跳过本次：... || continue
```

已落地 8 处新增执行点：`format_partition`、`format_disk`、`interactive_restore`（仅物理磁盘 `/dev/*`，测试 `/tmp/*.img` 不触发）、`istoreos_system_reset`、`wukongdaily_restore_system`、`wukongdaily_restore_from_url`、`istoreos_restore_system`、`istoreos_restore_from_url`。连同原有 2 处（`mf_state_restore` 与 `mf_dd_guard`），全脚本共 10 处 `mf_confirm_danger` 调用。

## 5. 主机密钥（N27）

```bash
mf_ssh_known_hosts_init() {
    local file="$MF_MOBUFAN_KNOWN_HOSTS" dir
    dir=$(dirname "$file")
    [[ -d "$dir" ]] || mkdir -p "$dir" || return 1
    chmod 700 "$dir" 2>/dev/null
    [[ -f "$file" ]] || (umask 077; : >"$file") || return 1
    chmod 600 "$file" 2>/dev/null
    printf '%s' "$file"
}

mf_ssh_hostkey_policy() {
    command -v ssh &>/dev/null || { printf '%s' 'ask'; return 0; }
    local ver
    ver=$(ssh -V 2>&1 | sed -E 's/^OpenSSH_([0-9]+)\.([0-9]+).*/\1.\2/')
    if [[ "$ver" =~ ^[0-9]+\.[0-9]+$ ]] && \
        awk -v v="$ver" 'BEGIN{split(v,a,"."); exit !(a[1]>7 || (a[1]==7 && a[2]>=6))}'; then
        printf '%s' 'accept-new'
    else
        printf '%s' 'ask'
    fi
}
```

禁止 `StrictHostKeyChecking=no`；禁止把 known_hosts 指向 `/dev/null`。

## 6. 凭据不进 argv（N26）

```bash
# 密码通过环境变量传，不出现在 ps 输出里
export SSHPASS="$password"
sshpass -e ssh -p "$port" "$user@$host" 'command'
unset SSHPASS
```

SMB 临时凭据文件：
```bash
smb_cifs_cred_file() {
    local server="$1" user="$2" pass="$3"
    local cred_file="$MF_STATE_DIR/smb_cred_${server//./_}"
    (
        umask 077
        printf 'username=%s\npassword=%s\n' "$user" "$pass" > "$cred_file"
    ) || return 1
    chmod 600 "$cred_file" 2>/dev/null
    printf '%s' "$cred_file"
}
```
配合 `trap` 清理临时凭据（`INT` / `TERM` / `EXIT`）。

## 7. 远程脚本执行（N28）

```bash
mf_run_remote() {
    local url="$1"
    local tmp
    tmp=$(mktemp "${TMPDIR:-/tmp}/mf_remote.XXXXXX") || return 1
    if ! mf_gh_download "$url" "$tmp" 2>/dev/null; then
        log_error "远程脚本下载失败: $url"
        rm -f "$tmp"
        return 1
    fi
    [[ -s "$tmp" ]] || { log_error "下载内容为空"; rm -f "$tmp"; return 1; }
    if ! bash -n "$tmp" 2>/dev/null; then
        log_error "远程脚本语法校验失败，已拒绝执行"
        rm -f "$tmp"
        return 1
    fi
    # 可选强校验：MF_REMOTE_SHA256="<url>=<sha256>"
    if [[ -n "${MF_REMOTE_SHA256:-}" ]]; then
        local expect="${MF_REMOTE_SHA256##*=}"
        local actual
        actual=$(sha256sum "$tmp" | awk '{print $1}')
        [[ "$expect" == "$actual" ]] || {
            log_error "远程脚本校验和不匹配，已拒绝执行"
            rm -f "$tmp"
            return 1
        }
    fi
    bash "$tmp"
    local rc=$?
    rm -f "$tmp"
    return $rc
}
```

**不得**因为加了重试链就跳过 `bash -n` 与 sha256 校验。

## 8. GitHub 加速 2A：候选加载与启动选优（N31/N33）

```bash
MF_GH_PROXY_CONF="$MF_STATE_DIR/gh_proxy.conf"
MF_GH_PROXY_LIST="$MF_STATE_DIR/gh_proxy_candidates.conf"
MF_GH_PROXY_TTL=1800

# 首次运行自动生成默认候选清单（已有文件绝不覆盖）
mf_gh_candidates_init() {
    [[ -e "$MF_GH_PROXY_LIST" ]] && return 0
    mf_state_init || return 1
    local tmp
    tmp=$(mktemp "$MF_STATE_DIR/.gh_candidates.XXXXXX" 2>/dev/null) || return 1
    cat > "$tmp" <<'EOF'
# GitHub 加速候选清单：一行一个，必须以 https:// 结尾，# 后为注释
# 2A 启动选优与 2B 下载故障转移共用；脚本自更新不会覆盖本文件
https://gh-proxy.com/https://
https://ghfast.top/https://
https://gh.kejilion.pro/https://
https://gh-proxy.net/https://
EOF
    chmod 600 "$tmp" 2>/dev/null
    mv -f "$tmp" "$MF_GH_PROXY_LIST" 2>/dev/null || { rm -f "$tmp"; return 1; }
    return 0
}

# 候选文件是唯一顺序来源；缺失或为空时回退默认 4 条（不写盘）
mf_gh_candidates_load() {
    MF_GH_PROXY_CANDIDATES=()
    [[ -r "$MF_GH_PROXY_LIST" ]] || {
        MF_GH_PROXY_CANDIDATES=("https://gh-proxy.com/https://" "https://ghfast.top/https://" \
                               "https://gh.kejilion.pro/https://" "https://gh-proxy.net/https://")
        return 0
    }
    local line
    while IFS= read -r line || [[ -n "$line" ]]; do
        line="${line%%#*}"
        line="${line//[[:space:]]/}"
        [[ "$line" == https://* && "$line" != "https://" ]] || continue
        [[ "$line" == "${MF_GH_PROXY_CANDIDATES[*]}" ]] && continue
        MF_GH_PROXY_CANDIDATES+=("$line")
    done < "$MF_GH_PROXY_LIST"
    [[ ${#MF_GH_PROXY_CANDIDATES[@]} -gt 0 ]] || \
        MF_GH_PROXY_CANDIDATES=("https://gh-proxy.com/https://" "https://ghfast.top/https://")
    return 0
}

mf_gh_probe() {
    command -v curl >/dev/null 2>&1 || return 1
    local probe="${1}raw.githubusercontent.com/kejilion/sh/main/beifen.sh"
    curl -fsSL --connect-timeout 2 --max-time 5 -o /dev/null "$probe" >/dev/null 2>&1
}

# 2A 决策链：手动指定 > 缓存(TTL 内) > 顺序探测 > 直连兜底
mf_gh_proxy_init() {
    if [[ -n "${MF_GH_PROXY:-}" ]]; then
        gh_proxy="$MF_GH_PROXY"; return 0
    fi
    local now cached ts p tmp
    now=$(date +%s)
    if [[ "${MF_GH_PROXY_RESET:-0}" != "1" && -r "$MF_GH_PROXY_CONF" ]]; then
        IFS='|' read -r cached ts < <(head -n1 "$MF_GH_PROXY_CONF")
        if [[ -n "$cached" && -n "$ts" && $((now - ts)) -lt "$MF_GH_PROXY_TTL" ]]; then
            gh_proxy="$cached"; return 0
        fi
    fi
    for p in "${MF_GH_PROXY_CANDIDATES[@]}"; do
        if mf_gh_probe "$p"; then
            gh_proxy="$p"
            mf_state_init || true
            tmp=$(mktemp "$MF_STATE_DIR/.gh_proxy.XXXXXX") || return 0
            printf '%s|%s\n' "$p" "$now" > "$tmp" && chmod 600 "$tmp" && mv -f "$tmp" "$MF_GH_PROXY_CONF" 2>/dev/null
            rm -f "$tmp"
            return 0
        fi
    done
    gh_proxy="https://"
}
```

启动钩子（**只读命令不探测不写盘**）：
```bash
case "${1:-}" in
-v | --version | -h | --help) gh_proxy="${MF_GH_PROXY:-https://}" ;;
*) mf_gh_candidates_init; mf_gh_candidates_load; mf_gh_proxy_init ;;
esac
```

## 9. GitHub 加速 2B：下载故障转移（N35）

```bash
mf_gh_prefix_list() {
    local p
    for p in "${MF_GH_PROXY_CANDIDATES[@]}"; do
        printf '%s\n' "$p"
    done
    printf '%s\n' "https://"     # 末尾直连兜底
}

mf_gh_accelerable() {
    case "$1" in
    https://raw.githubusercontent.com/* | \
    https://github.com/*/raw/* | \
    https://github.com/*/releases/download/* | \
    https://github.com/*/archive/* | \
    https://github.com/*.keys) return 0 ;;
    esac
    return 1
}

mf_gh_normalize_url() {
    local url="$1" prefix="${gh_proxy:-https://}"
    [[ "$prefix" == "https://" ]] && { printf '%s' "$url"; return 0; }
    case "$url" in
    https://gh-proxy.com/* | https://ghfast.top/* | https://gh.kejilion.pro/* | https://gh-proxy.net/*)
        printf '%s' "$url" ;;
    https://raw.githubusercontent.com/* | https://github.com/*)
        printf '%s' "${prefix}${url#https://}" ;;
    *) printf '%s' "$url" ;;
    esac
}

mf_gh_target_url() {
    local url="$1" prefix="$2"
    case "$url" in
    https://raw.githubusercontent.com/*) printf '%s' "${prefix}${url#https://}" ;;
    https://github.com/*/raw/* | https://github.com/*/releases/download/* | \
    https://github.com/*/archive/* | https://github.com/*.keys)
        printf '%s' "${prefix}${url}" ;;
    *) printf '%s' "$url" ;;   # api.github.com / releases 页面必须直连
    esac
}

mf_gh_download() {
    local url="$1" out="$2" p target ok=0
    shift 2
    command -v curl >/dev/null 2>&1 || return 1
    url="$(mf_gh_normalize_url "$url")"
    if ! mf_gh_accelerable "$url"; then
        curl -fsSL --connect-timeout 8 --max-time 180 -A "Mozilla/5.0" "$@" -o "$out" "$url" 2>/dev/null
        return $?
    fi
    while IFS= read -r p; do
        [[ -n "$p" ]] || continue
        target="$(mf_gh_target_url "$url" "$p")"
        if curl -fsSL --connect-timeout 8 --max-time 180 -A "Mozilla/5.0" "$@" -o "$out" "$target" 2>/dev/null && [[ -s "$out" ]]; then
            [[ "$p" == "https://" ]] || gh_proxy="$p"
            ok=1
            break
        fi
        rm -f "$out"
    done < <(mf_gh_prefix_list)
    [[ "$ok" -eq 1 ]]
}
```

关键约束：
- `api.github.com`、releases 页面、非 GitHub 地址**只请求一次**
- 成功只更新内存 `gh_proxy`，**不写** `gh_proxy.conf`（避免并发写坏缓存）
- 失败必须删除残留输出文件
- `MF_GH_PROXY` 手动指定时只试该前缀，不自动切走

## 10. 退出码与 CLI 入口（N05/N14/N23）

```bash
readonly MF_EXIT_OK=0
readonly MF_EXIT_FAIL=1
readonly MF_EXIT_USAGE=2
readonly MF_EXIT_PERM=3
readonly MF_EXIT_INTERRUPT=130

main() {
    list_color_init
    mf_cli_guard "$@" || exit $?
    case "${1:-}" in
    -v | --version) mf_version; exit "$MF_EXIT_OK" ;;
    -h | --help)    mf_usage;   exit "$MF_EXIT_OK" ;;
    esac
    if ! mf_is_interactive; then
        clear() { :; }
    fi
    ...
}
```

## 11. 交付模板（N38/N40）

每次交付固定四段：

1. **修改清单**：位置 → 改动（表格）
2. **关键代码**：可直接粘贴的片段
3. **验证与回滚**：`bash -n` 结果、冒烟结果表、回滚命令
4. **风险提示**：兼容性影响、需要用户确认的点

备份命令：
```bash
cp -p mobufan.sh mobufan.sh.bak.$(date +%Y%m%d_%H%M%S)
```

回归基线脚本：
```bash
T=$(mktemp -d) && export HOME="$T"
bash mobufan.sh --version;                          echo "version=$?"
bash mobufan.sh -h >/dev/null;                      echo "help=$?"
bash mobufan.sh </dev/null >/dev/null 2>&1;         echo "noarg_nontty=$?"
bash mobufan.sh m h >/dev/null;                    echo "m_h=$?"
bash mobufan.sh dd >/dev/null 2>&1;                echo "dd=$?"
bash mobufan.sh state path;                        echo "state_path=$?"
rm -rf "$T"
```
期望：`0 / 0 / 2 / 0 / 3 / 0`。

---

## 12. 包安装统一封装（N61）

```bash
mf_pkg_install() {
    # 兼容 GNU coreutils install 的选项式调用，避免把 -m 等选项当成包名
    if [[ "${1:-}" == -* ]]; then
        /usr/bin/install "$@"
        return $?
    fi
    [[ $# -eq 0 ]] && {
        log_error "未提供软件包参数!"
        return 1
    }

    local pkg mgr ver cmd_ver pkg_ver installed=false
    for pkg in "$@"; do
        installed=false
        ver=""
        if command -v "$pkg" &>/dev/null; then
            cmd_ver=$("$pkg" --version 2>/dev/null | head -n1 | tr -cd '[:print:]' | grep -oE '[0-9]+(\.[0-9]+)+' | head -n1 || echo "")
            [[ -n "$cmd_ver" ]] && ver="$cmd_ver"
        fi
        # 按 apt / yum / dnf / pacman / apk / zypper / opkg 顺序探测
        if command -v apt &>/dev/null; then
            mgr="apt"
        elif command -v yum &>/dev/null; then
            mgr="yum"
        elif command -v dnf &>/dev/null; then
            mgr="dnf"
        elif command -v pacman &>/dev/null; then
            mgr="pacman"
        elif command -v apk &>/dev/null; then
            mgr="apk"
        elif command -v zypper &>/dev/null; then
            mgr="zypper"
        elif command -v opkg &>/dev/null; then
            mgr="opkg"
        else
            log_error "未找到可用的包管理器"
            return 1
        fi
        # ... 按 $mgr 执行安装
    done
    return 0
}
```

调用方只写：`mf_pkg_install curl wget unzip`。

## 13. 系统识别统一函数（N62）

```bash
get_os_info() {
    if [ -f /etc/os-release ]; then
        . /etc/os-release
        echo "$PRETTY_NAME"
    elif [ -f /etc/redhat-release ]; then
        cat /etc/redhat-release
    elif [ -f /etc/issue ]; then
        head -n1 /etc/issue | sed 's/\\n//g; s/\\l//g'
    else
        echo "未知系统"
    fi
}
```

**禁止**在新增函数里裸写 `if [ -f /etc/os-release ]; then . /etc/os-release; ...`。

## 14. 服务启停统一封装（N63）

新增服务操作前先建统一封装，再由各业务调用：

```bash
mf_service_action() {
    local action="$1" service="$2"
    case "$action" in
    start | stop | restart | reload | enable | disable | status) ;;
    *) log_error "不支持的服务操作: $action"; return 2 ;;
    esac
    [[ -n "$service" ]] || { log_error "未指定服务名"; return 2; }

    if command -v systemctl &>/dev/null; then
        systemctl "$action" "$service"
        return $?
    fi
    if [ -x "/etc/init.d/$service" ]; then
        case "$action" in
        enable | disable) "/etc/init.d/$service" "$action" ;;
        *) service "$service" "$action" ;;
        esac
        return $?
    fi
    if command -v service &>/dev/null; then
        service "$service" "$action"
        return $?
    fi
    log_error "当前系统不支持服务管理: $service"
    return 1
}
```

用法：`mf_service_action restart nginx`。

## 15. 容器与 Compose 探测（N64/N65）

```bash
mf_docker_ready() {
    command -v docker &>/dev/null || return 1
    docker info &>/dev/null || return 1
    return 0
}

mf_compose_cmd() {
    if docker compose version &>/dev/null 2>&1; then
        printf '%s' "docker compose"
    elif command -v docker-compose &>/dev/null; then
        printf '%s' "docker-compose"
    else
        return 1
    fi
}
```

用法：`if ! mf_docker_ready; then log_error "Docker 未就绪"; return 1; fi`

## 16. 下载统一形态（N66）

```bash
# 通用下载（加静默 + 连接超时 + 总超时 + UA）
curl -fsSL --connect-timeout 10 --max-time 90 -A "Mozilla/5.0" -o "$tmp" "$url"

# GitHub 来源：优先 mf_gh_download 以获得故障转移能力
mf_gh_download "https://raw.githubusercontent.com/owner/repo/main/file.sh" "$tmp"
```

**禁止**裸 `curl "$url"` 或 `wget "$url"`（无静默、无超时）。

## 17. 备份命名统一（N67/N68）

```bash
local ts backup_dir backup_file
ts=$(date +%Y%m%d_%H%M%S)          # 统一下划线式
backup_dir="$HOME/backup_$ts"       # 统一 backup_ 前缀
backup_file="$backup_dir/backup_${name}_$ts.tar.gz"
```

## 18. root 权限检查统一封装（N70）

```bash
root_use() {
    clear
    if [ "$EUID" -ne 0 ]; then
        echo -e "\n${gl_zi}>>> ROOT登录检查 ${gl_hong}.${gl_huang}.${gl_lv}.${gl_bai}"
        echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
        echo -e "${gl_huang}提示: ${gl_bai}该功能需要root用户才能运行！"
        echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
        break_end
        mobufan
        return 1
    fi
    return 0
}
```

调用方统一写：
```bash
root_use || return 1
```
**禁止**裸写 `if [[ $EUID -ne 0 ]]; then ...`。

## 19. 权限位统一（N72）

```bash
# 改权限前先看现状
[[ "$(stat -c %a "$key_file" 2>/dev/null)" != "600" ]] && chmod 600 "$key_file" 2>/dev/null

mkdir -p "$dir" && chmod 700 "$dir"      # 目录 700
chmod 600 "$cred_file"                    # 凭据 600
chmod 700 "$script"                       # 脚本 700
```

| 对象 | 权限位 |
|---|---|
| 状态目录 | 700 |
| 凭据 / 密钥 | 600 |
| 备份文件 | 600 |
| 状态配置 | 600 |
| 普通脚本 | 700 / 755 |

## 20. 系统识别与权限判断统一入口（N62 / N70）

```bash
# 读取 /etc/os-release 的指定字段
# 支持: ID / ID_LIKE / NAME / VERSION_ID / VERSION_CODENAME / PRETTY_NAME
# 字段不存在时返回空串并返回非零，不向 stderr 输出噪声
mf_os_field() {
    local field="${1:-PRETTY_NAME}" value=""
    [[ -r /etc/os-release ]] || return 1
    value=$(. /etc/os-release 2>/dev/null; printf '%s' "${!field:-}")
    [[ -n "$value" ]] || return 1
    printf '%s' "$value"
}

# 取系统展示名（含 redhat-release / issue 回退）
get_os_info() {
    if [ -f /etc/os-release ]; then
        . /etc/os-release
        echo "$PRETTY_NAME"
    elif [ -f /etc/redhat-release ]; then
        cat /etc/redhat-release
    elif [ -f /etc/issue ]; then
        head -n1 /etc/issue | sed 's/\\n//g; s/\\l//g'
    else
        echo "未知系统"
    fi
}

# 判断是否 root（分支式，不阻断）
mf_is_root() {
    [[ "$EUID" -eq 0 ]]
}

# 阻断式权限检查（非 root 时返回上级菜单）
root_use() {
    clear
    if [ "$EUID" -ne 0 ]; then
        echo -e "\n${gl_zi}>>> ROOT登录检查 ${gl_hong}.${gl_huang}.${gl_lv}.${gl_bai}"
        echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
        echo -e "${gl_huang}提示: ${gl_bai}该功能需要root用户才能运行！"
        echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
        break_end
        mobufan
        return 1
    fi
    return 0
}
```

用法对照：

| 场景 | 写法 |
|---|---|
| 判断发行版 ID 做分支 | `distro_id=$(mf_os_field ID)` |
| 判断是否 Fedora 系 | `[[ "$(mf_os_field ID_LIKE)" == *fedora* ]]` |
| 展示系统版本 | `get_os_info` 或 `mf_os_field PRETTY_NAME` |
| 必须 root 才能继续 | `root_use || return 1` |
| 非 root 走 sudo 降级 | `if ! mf_is_root; then sudo ... ; fi` |

## 8. 服务、容器与 Compose 统一封装（N63–N65）

三个封装定义在脚本公共函数区（既有 `systemctl()` 兼容层之前），新增代码一律走封装：

```bash
mf_service_ctl() {
    local svc_name="${1:-}" svc_action="${2:-}"
    [[ -n "$svc_name" && -n "$svc_action" ]] || { log_error "mf_service_ctl 参数不完整"; return 2; }
    shift 2
    if command -v systemctl &>/dev/null; then
        systemctl "$svc_action" "$svc_name" "$@"
        return $?
    fi
    if command -v apk &>/dev/null || command -v rc-service &>/dev/null; then
        case "$svc_action" in
            enable) rc-update add "$svc_name" default "$@" ;;
            disable) rc-update del "$svc_name" default "$@" ;;
            is-enabled) rc-update show default "$@" | grep -qw "$svc_name" ;;
            *) service "$svc_name" "$svc_action" "$@" ;;
        esac
        return $?
    fi
    if [[ -x "/etc/init.d/$svc_name" ]]; then
        "/etc/init.d/$svc_name" "$svc_action" "$@"
        return $?
    fi
    command -v service &>/dev/null && service "$svc_name" "$svc_action" "$@"
}

mf_docker_ready() {
    command -v docker &>/dev/null && docker info &>/dev/null
}

mf_compose_cmd() {
    if command -v docker &>/dev/null && docker compose version &>/dev/null; then
        printf '%s' 'docker compose'
        return 0
    fi
    if command -v docker-compose &>/dev/null; then
        printf '%s' 'docker-compose'
        return 0
    fi
    return 1
}
```

调用对照：

| 场景 | 写法 |
|---|---|
| 重启/启停/自启服务 | `mf_service_ctl sshd restart`、`mf_service_ctl firewalld enable --now` |
| 探测本机 Docker 守护进程 | `mf_docker_ready \|\| { log_error "Docker 未运行"; return 1; }` |
| 执行 Compose 命令 | `"$(mf_compose_cmd)" up -d` |
| 需要显式未安装提示 | `local compose_cmd; if compose_cmd=$(mf_compose_cmd); then "$compose_cmd" down; else log_error "未找到 docker-compose 命令"; return 1; fi` |

保留例外见 `SKILL.md` N63 / N65；受影响调用点按 N76 补齐收尾分隔线时，循环菜单 `esac` 后的统一 `break_end` 属 T2 独立议题，不在本轮扩大改动。

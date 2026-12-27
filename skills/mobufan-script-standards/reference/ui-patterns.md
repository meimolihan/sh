# UI 代码模板（可直接粘贴）

> 对应 SKILL.md 的 E 组（菜单 UI、颜色与日志）、I 组（y/n 提示）、J 组（分隔线与标题）。

## 1. 颜色表（唯一来源，勿硬编码 ANSI）

```bash
list_color_init() {
    export gl_hui=$'\033[38;5;59m'
    export gl_hong=$'\033[38;5;9m'
    export gl_lv=$'\033[38;5;10m'
    export gl_huang=$'\033[38;5;11m'
    export gl_lan=$'\033[38;5;32m'
    export gl_bai=$'\033[38;5;15m'
    export gl_zi=$'\033[38;5;13m'
    export gl_bufan=$'\033[38;5;14m'
    export reset=$'\033[0m'
    export gl_cheng=$'\033[38;5;214m'
    export gl_tian=$'\033[38;5;117m'
    export gl_qing=$'\033[38;5;51m'
    export gl_ok=$'\033[38;5;46m'
    export gl_reset=$'\033[0m'
}
```

## 2. 分隔线（N46）

```bash
echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
```

48 个 `—`（U+2014），前缀 `${gl_bufan}`、后缀 `${gl_bai}`。
主菜单 ASCII 艺术区下的窄分隔线用 24 个 `—`（既有例外，保留）。

## 3. 菜单主标题块（N47）

```bash
linux_Settings() {
    while true; do
        clear
        echo -e "${gl_zi}>>> 系统工具${gl_bai}"
        echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
        echo -e "${gl_bufan}1.  ${gl_bai}关闭服务器          ${gl_bufan}2.  ${gl_bai}重启服务器"
        echo -e "${gl_bufan}3.  ${gl_bai}切换系统语言        ${gl_bufan}4.  ${gl_bai}切换系统更新源"
        echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
        read -r -e -p "$(echo -e "${gl_bai}请输入你的选择: ")" choice || return 130

        case "$choice" in
        1) linux_shutdown_server ;;
        2) linux_reboot_server ;;
        0) cancel_return "主菜单"; mobufan ;;
        00 | 000 | 0000) exit_script ;;
        *) handle_invalid_input ;;
        esac
        break_end
    done
}
```

要点：
- `clear` 只在独立一级菜单开头
- 序号 `${gl_bufan}`，文字 `${gl_bai}`，一行两列
- 末尾分隔线后再 `read`
- `read` 带 `|| return 130` 兜底 EOF

## 4. 菜单子标题块（N48）

```bash
    echo -e ""
    echo -e "${gl_huang}>>> 菜单子标题${gl_bai}"
    echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
    # 此处放内容（列表、状态、说明）
    echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
    read -r -e -p "$(echo -e "${gl_bai}请输入你的选择: ")" choice || return 130
```

子标题用 `${gl_huang}`（区别于主标题 `${gl_zi}`），前面先 `echo -e ""` 空一行，**不加 `clear`**。

### 4.1 菜单子面板统一包裹（N75）

菜单分支直接调用业务函数输出列表、表格、状态提示或清理结果时，按 74 / 75 菜单统一样式包裹（不加 `clear`）：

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

- 空行 + `${gl_huang}` 子标题 + 前后各一条 48 个 `—` 分隔线 + `break_end`
- 子标题文字与菜单选项语义一致（如选项 5 为 `>>> 清理临时残留文件`）
- 若函数内部自带 `${gl_huang}>>> …` 子标题或成对分隔线，先抽离交由菜单分支统一包裹，禁止重复输出；完整交互子标题的分支不重复包裹
- 非 TTY 降级路径只输出数据本身，不加子标题与分隔线

### 4.2 正文收尾分隔线（N76）

任何正文输出后以 `break_end`（`操作完成` + `按任意键继续`）或自定义 `按任意键继续` 收尾时，最后一条正文与该收尾之间必须补一条 48 个 `—` 的 `${gl_bufan}` 分隔线：

```bash
            log_ok "操作结果"
            echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
            break_end
```

- 与 N75 配套：N75 管面板开头与结尾，N76 覆盖**所有**正文收尾（含普通工具函数与内层 `if` 提前返回分支）
- 缩进与收尾语句一致；`break_end` 函数自身定义内部不加
- 被调用函数已在正常路径输出收尾分隔线时不重复补，但其提前返回分支仍须补齐
- 非 TTY 降级路径不加

### 4.3 暂停归属统一（N76 补充）

菜单分支调用的业务函数内部**不放 `break_end`**，由调用方菜单分支统一在调用后补 `break_end`，保证同一菜单各选项写法一致；禁止「函数内暂停、调用处不暂停」与「调用处也暂停」两种不一致形态。子菜单函数内各分支正文仍须自带收尾分隔线。

```bash
        4)
            OpenClash_install_core
            break_end
            ;;
```

- 子菜单 `0` 分支应 `cancel_return "<上一级菜单名>"; return 0` 返回调用方，避免直接 `mobufan` 跳主菜单导致调用处 `break_end` 不可达
- 已落地参考：`OpenClash_menu` 选项 4（v2.1.9 起）

### 4.4 子面板主动取消不二次确认（N76 补充）

选择类子面板输入 `0` / 空取消或 EOF 时，子函数返回专用取消码（如 `3` / `130`），调用方菜单分支直接 `continue` 回到上一级菜单，不执行 `break_end`、不打印「操作完成 / 按任意键继续」。

```bash
# 子面板选择函数
    read -r -e -p "$(echo -e "${gl_bai}请输入编号 (${gl_huang}0${gl_bai} 取消): ")" choice || return 130
    # 3 = 主动取消：调用方直接返回菜单，不执行 break_end 二次确认
    [[ -z "$choice" || "$choice" == "0" ]] && return 3

# 调用方菜单分支
        2)
            mf_state_files_view
            rc=$?
            # 主动取消（3）或 EOF（130）直接返回菜单，不显示「操作完成 / 按任意键继续」
            if (( rc == 3 || rc == 130 )); then
                continue
            fi
            (( rc == 0 )) || echo -e "${gl_bufan}————————————————————————————————————————————————${gl_bai}"
            break_end
            ;;
```

- 取消码与业务错误码（如 `2` 无效编号、`1` 文件不存在）分开，避免误跳过收尾
- **禁止主动取消写死 `return 0`**：`0` 代表业务成功，调用方按 N76 收尾会触发二次确认；改返回 `3` 并由调用链透传（如 `mf_compose_dir_picker "$@" || return $?`）。区别：§4.3 中 `0) cancel_return "<上一级菜单名>"; return 0` 是「暂停归属统一」的合法子菜单形态，勿一并改动
- 同一菜单内既有 `break_end; continue` 的 `0` 分支应去掉 `break_end` 直接 `continue`，让循环顶部 `clear` 重绘菜单
- 错误输入仍按 N76 补收尾分隔线 + `break_end`；正常路径已自带收尾分隔线时不重复补
- 已落地参考：系统工具 75 选项 2、系统工具 73 `mf_backup_root_set`、`mf_compose_dir_picker`、`show_compose_commands_menu` 选项 25（v2.2.0 起）

**自循环子菜单变体**：子函数自身含 `while :` 与「0. 返回」时，`0` 分支直接 `return 3`，调用方分支**不补收尾分隔线、不调 `break_end`**（否则成为不可达代码）：

```bash
# 子菜单函数
        0) return 3 ;;  # 主动返回：调用方直接回到菜单，不执行 break_end 二次确认

# 调用方菜单分支
        3)
            # 子菜单「0. 返回」直接 return 3 回到本菜单，无 break_end 二次确认
            mf_state_files_paths_edit
            ;;
```

- 已落地参考：系统工具 75 选项 3（`mf_state_files_paths_edit`）

## 5. y/n 确认提示（N41–N45）

### 标准形态

```bash
read -r -e -p "$(echo -e "${gl_bai}确定要重启服务器吗？ (${gl_lv}y${gl_bai}/${gl_hong}N${gl_bai}): ")" confirm
if [[ ! "$confirm" =~ ^[Yy]$ ]]; then
    log_info "已取消"
    return 0
fi
```

### 三选项（带 0 返回）

```bash
read -r -e -p "$(echo -e "${gl_bai}是否覆盖？ (${gl_lv}y${gl_bai}/${gl_hong}N${gl_bai}/${gl_huang}0${gl_bai}返回): ")" overwrite
case "$overwrite" in
[Yy]) do_overwrite ;;
[Nn]) log_info "已取消" ;;
0) cancel_return "上一级" ;;
*) handle_invalid_input ;;
esac
```

### case 风格（部分旧代码用法，等价）

```bash
read -r -e -p "$(echo -e "${gl_bai}确定重启服务器吗？ (${gl_lv}y${gl_bai}/${gl_hong}N${gl_bai}): ")" choice
case "$choice" in
[Yy]) server_reboot ;;
[Nn]) log_info "已取消重启服务器" ;;
esac
```

### 危险提示用红色强调

```bash
read -r -e -p "$(echo -e "${gl_hong}终极清理：镜像+容器+网络+构建缓存！${gl_bai} 继续？ (${gl_lv}y${gl_bai}/${gl_hong}N${gl_bai}): ")" sure
[[ "$sure" =~ ^[Yy]$ ]] || return
```

### 规则要点

| 项 | 规则 |
|---|---|
| 提示结构 | `$(echo -e "…")` 包裹，内层颜色变量 |
| `y` 颜色 | `${gl_lv}`（绿） |
| 默认项 | 大写 `N`，`${gl_hong}`（红），**回车即拒绝** |
| 判定 | `[[ "$var" =~ ^[Yy]$ ]]`（统一此写法） |
| 空输入 | 一律走 No 分支，绝不当作 Yes |
| 变量名 | 语义化小写下划线 |
| EOF | `read` 后带 `\|\| return 130` |

## 6. 序号颜色例外白名单（N47 附注）

| 序号 | 颜色 | 含义 |
|---|---|---|
| `N.`（普通项） | `${gl_bufan}` | 默认 |
| `0.` | `${gl_huang}` | 返回上一级 |
| `00.` | `${gl_hong}` | 退出脚本 |
| `66.` / `666.` | `${gl_lv}` | 特殊功能项（如脚本更新） |

这 164 处是刻意语义区分，**新增菜单项不要把它们统一成 `${gl_bufan}`**。

## 7. 日志函数（N21）

```bash
log_info()  { echo -e "${gl_lan}[信息] ${gl_bai}$*"; }
log_ok()    { echo -e "${gl_lv}[成功] ${gl_bai}$*"; }
log_warn()  { echo -e "${gl_huang}[警告] ${gl_bai}$*"; }
log_error() { echo -e "${gl_hong}[错误] ${gl_bai}$*" >&2; }
```

## 8. 交互守卫（N14/N15）

```bash
mf_is_interactive() { [[ -t 0 && -t 1 ]]; }

mf_cli_guard() {
    [[ $# -eq 0 ]] && mf_is_interactive && return 0
    [[ $# -eq 0 ]] && { mf_usage; return "$MF_EXIT_USAGE"; }
    return 0
}
```

动画类函数首行：
```bash
exit_animation() {
    mf_is_interactive || return 0
    ...
}
```

`break_end`：
```bash
break_end() {
    mf_is_interactive || return 0
    echo -e "${gl_lv}操作完成${gl_bai}"
    echo -e "${gl_bai}按任意键继续 ${gl_hong}.${gl_huang}.${gl_lv}.${gl_bai}\c"
    read -r -n 1 -s -r -p ""
    echo ""
    clear
}
```

## 9. 非交互降级

```bash
if ! mf_is_interactive; then
    clear() { :; }   # 非 TTY 下所有 clear 变 no-op，避免污染日志
fi
```

## 10. 主菜单骨架（新增顶层入口时照抄）

```bash
mobufan_sh() {
    mobufan_sh_update
    while true; do
        clear
        echo -e "${gl_bufan}╔╦╗╔═╗╦  ╦ ╦╔═╔═╗╦ ╦ ╔═╗╦ ╦"
        echo -e "${gl_bufan}║║║║ ║╠═╗║ ║╠═╠═╣║╲║ ╚═╗╠═╣"
        echo -e "${gl_bufan}╩ ╩╚═╝╚═╝╚═╝╩ ╩ ╩╩ ╩.╚═╝╩ ╩${gl_bai}"
        echo -e "${gl_bufan}墨不凡脚本工具箱 ${gl_huang}v$sh_v${gl_bai}"
        echo -e "${gl_bufan}————————————————————————${gl_bai}"   # 24 个窄分隔线
        echo -e "${gl_bufan}1.  ${gl_bai}系统信息"
        ...
        read -r -e -p "$(echo -e "${gl_bai}请输入你的选择: ")" choice || return 130
        case "$choice" in
        ...
        esac
        break_end
    done
}
```

---

## 11. 表格输出四段式（N50/N51/N52/N53/N74）

```bash
list_beautify_example() {
    {
        # ① 表头
        printf "%s%-20s\t%-8s\t%-12s%s\n" "$gl_hui" "名称" "值" "类型" "$reset"
        # ② 同宽分隔行
        printf "%s%-20s\t%-8s\t%-12s%s\n" "$gl_hui" "--------------------" "--------" "------------" "$reset"
        # ③ 数据行着色
        some_command | awk -v green="$gl_lv" -v yellow="$gl_huang" -v gray="$gl_hui" \
                         -v white="$gl_bai" -v reset="$reset" '
            BEGIN {FS=" "; OFS="\t"}
            { print green $1 reset, yellow $2 reset, gray $3 reset, white $4 reset }
        '
        # ④ 终端对齐
        column_if_available
    }
}
```

列宽基线：20 / 12 / 10 / 8 / 6 / 15 / 18 / 25 / 30 / 40。

## 12. `column_if_available`（N53）

```bash
column_if_available() {
    if command -v column &> /dev/null; then
        column -t -s $'\t'
    else
        cat
    fi
}
```

## 13. `sleep_fractional`（N54）

```bash
sleep_fractional() {
    local seconds=$1
    if sleep "$seconds" 2>/dev/null; then return 0; fi
    if command -v perl >/dev/null 2>&1; then perl -e "select(undef, undef, undef, $seconds)"; return 0; fi
    if command -v python3 >/dev/null 2>&1; then python3 -c "import time; time.sleep($seconds)"; return 0; fi
    if command -v python >/dev/null 2>&1; then python -c "import time; time.sleep($seconds)"; return 0; fi
    local int_seconds
    int_seconds=$(echo "$seconds" | awk '{print int($1+0.999)}')
    sleep "$int_seconds"
}
```

## 14. `handle_y_n`（N73）

```bash
handle_y_n() {
    echo -ne "\r${gl_hong}无效的选择，请输入 ${gl_bai}(${gl_lv}y${gl_bai}或${gl_hong}N${gl_bai}) ${gl_hong}.${gl_huang}.${gl_lv}.${gl_bai}\c"
    sleep_fractional 0.3
    echo -ne "\r${gl_huang}无效的选择，请输入 ${gl_bai}(${gl_lv}y${gl_bai}或${gl_hong}N${gl_bai}) ${gl_hong}.${gl_huang}.${gl_lv}.${gl_bai}\c"
    sleep_fractional 0.3
    echo -ne "\r${gl_lv}无效的选择，请输入 ${gl_bai}(${gl_lv}y${gl_bai}或${gl_hong}N${gl_bai}) ${gl_hong}.${gl_huang}.${gl_lv}.${gl_bai}\c"
    sleep_fractional 0.6
    return 2 # 2 表示"输入非法"
}
```

调用形态（y/n 专用分支）：
```bash
case "$choice" in
[Yy]) do_it ;;
[Nn]) log_info "已取消" ;;
*) handle_y_n ;;
esac
```

## 15. 菜单层级变量约定（N58/N59）

| 层级 | 标题色 | 输入变量 | 示例 |
|---|---|---|---|
| 一级 | `${gl_zi}` | `choice` | 主菜单、系统工具 |
| 二级 | `${gl_huang}` | `sub_choice` | 面板内子项 |
| 子标题块 | `${gl_huang}` | `choice` | 状态提示块 |

## 16. 失败分支标准形态（N56）

```bash
[[ -n "$value" ]] || { log_error "参数为空"; return 2; }
command -v sshpass &>/dev/null || { log_error "未安装 sshpass"; return 127; }
some_cmd || { log_error "执行失败: $target"; return 1; }
```

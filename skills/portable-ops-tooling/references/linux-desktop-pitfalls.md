# Linux 桌面、终端与提权小工具踩坑库

> 按需参考文档：仅在工具涉及 Linux 桌面启动器、原生轻量 GUI（GTK/PyGObject）、多 Python 环境、`sudo` 提权包装、进程匹配或终端日志读取时加载。主流程约束仍以 [SKILL.md](../SKILL.md) 为准。

## 1. 系统 `/usr/bin/python3` 与 conda/venv 抢占及 GTK 版本冲突

- **`gi` / PyGObject 消失陷阱**：当用户在 `~/.bashrc` 激活了 conda 或 venv 时，脚本若写 `#!/usr/bin/env python3`，极易命中不含系统 `python3-gi` 绑定的环境并直接 `ModuleNotFoundError`。
  - **对策**：调用原生 GTK/桌面绑定的轻量 GUI 入口显式优先探测 `/usr/bin/python3`，并在报错时给出安装/切换提示。
- **GTK3 与 Gdk 4.0 命名空间抢占**：在同时装有 GTK3 与 GTK4 的发行版上，仅调用 `gi.require_version("Gtk", "3.0")` 有时会触发 `Requiring namespace 'Gdk' version '3.0', but '4.0' is already loaded`。
  - **对策**：在 `from gi.repository import Gtk` 之前，**先显式锁定** `gi.require_version("Gdk", "3.0")`，再调用 `gi.require_version("Gtk", "3.0")`。

## 2. `sudo -E` 环境丢失与跨进程 IPC 同用户归属

- **`PYTHONPATH` 与用户 `site-packages` 裁剪**：出于安全策略（`secure_path` / `env_reset`），即便执行 `sudo -E`，部分环境变量（如 `PYTHONPATH`、`LD_LIBRARY_PATH`）仍会被 `sudo` 重置，导致提权后找不到用户态安装的 Python 包。
  - **对策**：在运行命令前动态解析真实调用用户（`SUDO_USER` + `getent passwd`）及其所需路径，通过 `sudo -E env PYTHONPATH="..." <cmd>` 显式透传，切勿写死个人路径。
- **IPC / 共享内存归属一致**：若两个协同进程需要通过共享内存、Unix Socket 或临时文件通信，一个以普通用户启动、另一个以 `root` 启动，可能出现权限拒绝或互不可见。
  - **对策**：在探测阶段核实双进程是否需同一有效 UID / `HOME`；需要协同则保持一致提权策略，并提前提示原因。

## 3. `pgrep` / `pkill` 防自杀陷阱

- 当包装脚本使用 `pkill -f <keyword>` 或 `pgrep -f <keyword>` 查找/停止目标进程时，若**终端模拟器窗口标题（`--title`）**、查状态脚本自身文件名或 `bash -c` 外层命令行里恰好包含 `<keyword>`，极易把自己、包装器或正在查看状态的终端一并误杀。
- **对策**：
  - 优先使用精确进程名/PID 文件/可执行路径比对（如读取 `/proc/<pid>/cmdline` 或精确匹配 `argv[0]`/`argv[1]` 并排除当前 `$$` 与父进程 `$PPID`）；
  - 终端窗口 `--title` 使用面向人类的展示名，避免直接塞入目标脚本文件名或进程特征词。

## 4. 中英文桌面目录解析与 GNOME 右键动作限制

- **中英文路径兼容**：Linux 桌面目录可能是 `~/Desktop`、`~/桌面` 或自定义路径，写死 `~/Desktop` 在中文系统上会失败或错建目录。
  - **对策**：优先调用 `xdg-user-dir DESKTOP`，失败时依次回退检查 `~/Desktop` 与 `~/桌面`，并在安装摘要中打印实际写入路径。
- **GNOME `Desktop Icons NG`（`ding`）限制**：在 Ubuntu 等使用 `ding` 扩展的 GNOME 桌面上，`.desktop` 文件内定义的 `[Desktop Action ...]` **通常不会**出现在桌面图标的右键菜单里（只可能在应用抽屉/Dock 中显示）。
  - **对策**：切勿在未实测时向用户承诺“右键桌面图标即可选子动作”；若需一键多动作（如启动/查状态/停止），优先采用双击打开极简启动器面板或独立入口。

## 5. 多终端模拟器回退链与双层防静默兜底

- 不同 Linux 桌面预装终端与接收参数不一（如 `gnome-terminal -- ...`、`x-terminal-emulator -e ...`、`konsole -e ...`、`xfce4-terminal -e ...`、`xterm -e ...`）。
- **推荐实践**：
  - 封装统一终端启动函数，按可用性依次回退，并在终端内命令执行完毕后打印醒目的 `[成功]` / `[失败: 退出码]` 与自救命令，最后用 `read -r -p "按回车键关闭窗口..."` 驻留防闪退；
  - 若**所有终端均未找到**或**启动前置校验直接失败**（例如核心解释器缺失、配置文件损坏），立即调用 `notify-send` / `zenity --error` / `kdialog` / 原生对话框兜底展示原因，杜绝「双击桌面图标毫无反应」。

## 6. 脏日志控制字符容错与中文字体字形安全

- **日志含 `NUL` 字节**：二进制片段、崩溃转储或串口输出混入日志后，部分文本工具或 `grep` 会将其误判为二进制文件直接拒绝处理，或导致界面渲染异常。
  - **对策**：读取未知日志进行截尾展示时使用 `tr -d '\000'` 过滤空字节（或以 Python `errors="replace"` 安全读取），确保状态/日志查看稳定不崩。
- **常见中文字体缺字形**：部分 Emoji 或偏僻 Unicode 控制图标（如 `⏹`）在 `Noto Sans CJK SC` 等常见字体中缺失，会渲染成方框豆腐块。
  - **对策**：按钮与状态标签优先选用常见全字库几何符号（如 `▶`、`■`、`●`）或直接配合中文短标签（`[启动]`、`[停止]`、`[运行中]`），避免纯冷门符号表意。

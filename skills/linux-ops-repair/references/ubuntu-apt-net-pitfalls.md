# Ubuntu / APT / 网络与离线镜像运维踩坑库

> 按需参考文档：仅在修复任务涉及 Ubuntu/Debian APT、Realtek 外置网卡驱动、`>4 GiB` ISO9660 离线恢复或 NetworkManager/netplan 时加载。主流程约束仍以 [SKILL.md](../SKILL.md) 为准。

## 1. APT 基线冻结、`dpkg --configure -a` 顺序与包锁陷阱

- **隐式升级风险**：执行 `apt-get upgrade`、`dist-upgrade` 或 `do-release-upgrade` 会连带替换内核与基础库，破坏已验证的 ABI/驱动组合。补齐缺失包时优先锁定源并只装显式包名（`apt-get install -y --no-install-recommends <pkg>`）。
- **包状态修复触发副作用**：若存在半配置状态的驱动/DKMS 包（如中断的 `postinst`），先执行 `dpkg --configure -a` 可能在用户确认驱动策略前自动触发内核模块编译、`update-initramfs` 或服务重启。
  - **对策**：遵守「先锁定高危策略与跳过标记，再执行包一致性修复」的顺序；执行前检查 `dpkg --audit` 与 `/var/log/dpkg.log`。
- **后台自动更新占锁**：`/var/lib/dpkg/lock-frontend`、`/var/lib/apt/lists/lock` 或 `/var/cache/apt/archives/lock` 常被 `unattended-upgrades` 短暂占用。
  - **对策**：使用 `fuser` / `flock` / `DPkg::Lock::Timeout` 等待并如实提示占锁进程，**严禁 `rm -f` 锁文件**。

## 2. Realtek 外置驱动（如 `r8125` vs 内核 `r8169`）与 `/boot` 空间

- **黑名单双刃剑**：外置 2.5G 网卡驱动（如 `r8125`）常需要写入 `/etc/modprobe.d/` 黑名单屏蔽内核自带 `r8169`，否则两者抢占设备。但若外置驱动未匹配当前内核或编译失败，黑名单反而会导致**有线网卡彻底失联**。
  - **对策**：属典型 **Tier 3 变更**；先核查 `lspci -nnk`、当前内核版本 `uname -r`、对应 `linux-headers-$(uname -r)` 与目标模块是否确实存在且加载兼容，再由用户显式确认是否安装；非交互模式默认 `skip`。
- **`initramfs` 与 `/boot` 满盘风险**：写入 `modprobe.d` 黑名单或安装驱动后常需执行 `update-initramfs -u -k <ver>`，若 `/boot` 剩余空间不足可能产出损坏的 initrd 导致无法开机。
  - **对策**：动手前用 `df -h / /boot` 核查剩余空间，保留原 `initrd` 或备份快照，确保至少有足够余量再执行更新。

## 3. `>4 GiB` ISO9660 离线镜像多段 extent 提取

- **常见截断陷阱**：当离线系统安装镜像（如含大 `filesystem.squashfs`）超过 4 GiB 时，ISO9660/Rock Ridge 中该文件会被拆分为多个连续或非连续的 extent。部分老旧工具或仅读取首个 extent 的解析方式会静默截断文件，导致后续 `unsquashfs` 报校验错误或丢包。
- **稳妥提取流程（免挂载/受限环境通用）**：
  1. 用 `isoinfo -R -l -i <iso>` 检查目标文件是否出现多行同名记录（即多段 extent）；
  2. 按记录的逻辑块起始偏移与字节长度逐段用 `dd` 顺序拼接成完整镜像文件（核对总字节数与校验值）；
  3. 优先通过只读方式（`unsquashfs -l` 预览，再 `unsquashfs -d <out> <squashfs> <target_path>` 精准解压所需 `.deb`、源码或模块），避免无必要地把数 GB 全部解压写满磁盘。
- **补充**：宿主机有 `mount -o loop,ro` 权限且内核支持时可直接只读挂载验证，但仍建议对比文件大小以确认无截断。

## 4. NetworkManager 活跃 UUID 追加 IP vs `systemd-networkd` / `netplan`

- **不要覆盖既有连接配置**：在桌面版或 NetworkManager 接管的 Ubuntu 上，直接重写连接文件或覆盖 `ipv4.addresses` 会冲掉现场原有静态 IP、DNS 或路由。
  - **安全做法（非主管理口优先）**：
    1. 先用 `nmcli -t -f UUID,DEVICE,TYPE,STATE con show --active` 确认当前活跃连接 `UUID` 与对应设备（禁硬编码 `eth0` / `enpXsY`）；
    2. 检查目标地址是否已存在于 `ip -4 addr show dev <iface>` 或连接属性中，已存在则跳过；
    3. 需要追加副地址时，使用增量语法：`nmcli con mod <uuid> +ipv4.addresses "<secondary-ip/prefix>"`（确保 `ipv4.method` 兼容，必要时仅改策略前先备份连接文件）；
    4. 使用平滑生效命令 `nmcli device reapply <iface>`，尽量避免 `con down` 造成瞬断；变更前后记录 `ip addr` 与 `ip route` 供回滚比对。
- **无 `nmcli` 的 Server 环境（`systemd-networkd` / `netplan`）**：
  - 不可一刀切禁止修改 `netplan`，而是先检查 `/etc/netplan/*.yaml` 权限与 renderer，写入前备份原文件，依次执行 `netplan generate`（语法校验）→ **在远程 SSH 场景下优先使用 `netplan try --timeout 60`**（失联未确认即自动回退），禁止盲跑无保护的 `netplan apply`。

## 5. 可选诊断工具的透明留存规范

- 在环境修复清单中，除强依赖运行库外，常包含辅助诊断或链路检查工具（如 `ethtool`、`iperf3`、`pciutils` 等）。
- **透明原则**：若某工具非业务启动强依赖、但对现场排障有价值或团队约定保留，**不要为了“精简”默默删除，也不要误标为“致命缺失”**；应在 `REPAIR-PLAN.md` 矩阵及脚本注释中明确标注 `[可选/诊断增强]` 与其具体用途，既保证清单诚实，也方便新接手工程师理解为什么保留该项。

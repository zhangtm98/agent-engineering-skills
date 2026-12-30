# Agent Engineering Skills

一套面向 AI 编程助手（Antigravity、Claude Code、Cursor、Codex 等遵循 [Agent Skills](https://agentskills.io) 规范的工具）的**四象限正交工程与运维 Skill 套件**。

> **English Summary**: An orthogonal 4-quadrant Agent Skills suite covering **0→1 software engineering** (`framework-first-dev`), **embodied AI & robotics with deterministic safety arbitration** (`embodied-feature-dev`), **industrial Linux ops troubleshooting & idempotent repair** (`linux-ops-repair`), and **humane lightweight utilities & portable ops toolkits** (`portable-ops-tooling`). Each skill includes strict guardrails, modular templates, and on-demand pitfall references with zero mutual routing conflicts.

---

## 为什么做这套 Skill？

AI 写代码常见四类真实翻车场景：
1. **新建软件**：从空目录盲目手搓底层轮子、混用包管理器、伪造测试通过；
2. **具身 / 机器人**：绕开中间件手搓通信、弄错坐标系/时钟源，甚至让上层策略直接驱动电机；
3. **Linux 宿主机排障**：盲目 `apt upgrade` 破坏环境基线、无备份直写 `/etc`、删锁硬闯或远端改网导致 SSH 失联；
4. **日常小工具**：要么被强套重型脚手架与安装包仪式，要么双击毫无反应、终端闪退或甩一屏裸堆栈。

本套件通过 **4 个边界清晰、互不抢夺路由的 Skill** 分别锁定各自领域的工程底线与人机边界。

---

## 四象限适用边界速查

| 任务特征 | 对应 Skill | 核心工作流与硬约束 |
| --- | --- | --- |
| **正式软件工程**（Web / API / 全栈 / SDK / 工程级 CLI / 多页 GUI / 含数据库服务） | [`framework-first-dev`](./skills/framework-first-dev/SKILL.md) | `SPEC.md` 先行 → 官方脚手架非交互初始化 → 端到端纵向切片验证；轻量/完整分档 |
| **具身智能与机器人**（ROS 2 / Dora / 感知 / 标定 TF / 规划控制 / VLA / 遥操作） | [`embodied-feature-dev`](./skills/embodied-feature-dev/SKILL.md) | 现场与机载探查 → 通信/坐标/安全包络契约 → **唯一安全仲裁层** → L1–L4 分级验证（真机严格人工执行） |
| **修改宿主 Linux 系统状态**（依赖与包状态 / 驱动 / 内核 / 引导 / 网络 / SSH / 防火墙） | [`linux-ops-repair`](./skills/linux-ops-repair/SKILL.md) | 只读取证 → **Tier 0–3 爆炸半径分级**（现场 Track A / 脚本 Track B 双轨）→ 默认基线冻结、原子预检写入与一键回滚 → L1–L4 运维验证 |
| **用户态轻量实用工具**（本机快捷脚本 / 日常 CLI / 桌面启动器 / 跨机便携工具包） | [`portable-ops-tooling`](./skills/portable-ops-tooling/SKILL.md) | **T1 单兵极速档**（免安装器/免打包）+ **T2 跨机工具包档**（自动探测与隔离 `HOME` 闭环）+ **六大人性化体感契约**与双层防静默 |

**两个常见易混分界**：
- **工程级 CLI（`framework-first-dev`） vs 轻量实用小工具（`portable-ops-tooling`）**：需要工程脚手架、锁文件、多模块测试、复杂 UI 或持久化数据库走前者；日常顺手小脚本、快捷 CLI、桌面启动器或便携工具包走后者。
- **改宿主系统（`linux-ops-repair`） vs 造用户态工具（`portable-ops-tooling`）**：凡改宿主包状态、内核、驱动、引导或系统网络配置走前者；只封装日常启停、状态查看或效率动作（即使运行时按需交互 `sudo`）走后者。

---

## 目录结构

```text
agent-engineering-skills/
├── README.md
├── LICENSE
└── skills/
    ├── framework-first-dev/
    │   ├── SKILL.md
    │   └── resources/SPEC-template.md
    ├── embodied-feature-dev/
    │   ├── SKILL.md
    │   └── resources/SPEC-template.md
    ├── linux-ops-repair/
    │   ├── SKILL.md
    │   ├── resources/REPAIR-PLAN-template.md
    │   └── references/ubuntu-apt-net-pitfalls.md
    └── portable-ops-tooling/
        ├── SKILL.md
        ├── resources/TOOL-SPEC-template.md
        └── references/linux-desktop-pitfalls.md
```

---

## 快速安装

### 方式 1：使用 `skills` CLI 一键安装（推荐）

```bash
npx skills add zhangtongming/agent-engineering-skills
```

### 方式 2：手动克隆安装（通用，适用于 Antigravity / Claude Code / Cursor / Codex）

```bash
git clone https://github.com/zhangtongming/agent-engineering-skills.git

# 个人全局安装（Linux / macOS）
mkdir -p ~/.agents/skills
cp -r agent-engineering-skills/skills/* ~/.agents/skills/
```

> - **Windows** 全局目录：`%USERPROFILE%\.agents\skills\`
> - **团队项目共享安装**：将 `skills/*` 复制到目标代码仓库根目录下的 `.agents/skills/` 并提交 Git。
> - **私有目录兼容**：若使用仅读取私有目录的客户端，可同步放入 `~/.gemini/config/skills/` 或 `~/.claude/skills/`。
> - 请将每个 Skill 子文件夹（含内部的 `resources/` 与 `references/`）**整体复制**，不要只拷贝单个 `SKILL.md`。

---

## 使用示例

安装后直接用自然语言描述需求即可自动触发，也可用 `/<skill-name>` 精确点名：

- **通用软件 0→1**：`/framework-first-dev 帮我新建一个 React + FastAPI 的后台管理项目`
- **机器人功能开发**：`/embodied-feature-dev 在当前 ROS 2 工作空间新增深度相机与雷达时间同步节点`
- **Linux 宿主机修复**：`/linux-ops-repair 排查这台 Ubuntu 网卡掉线并写一个幂等补齐脚本（默认不升级系统内核）`
- **轻量小工具（T1 单兵极速）**：`/portable-ops-tooling 写个单文件一键查看/启停本地服务的小工具，报错说人话，直接做`
- **跨机便携工具包（T2）**：`/portable-ops-tooling 做一个自动检索工程目录并一键生成桌面快捷启动的便携工具包`

### 日常配合技巧

1. **想少问快推？加一句「直接做」**：跳过中间文档停顿，AI 会将保守默认写入假设段并直接推进（其中 T1 小工具免落盘 SPEC / 安装器 / 压缩包，Tier 3 高危运维项仍默认安全跳过）。
2. **跨窗口无缝续跑**：各模板的 `## 进度` 段均使用 `- [ ]` / `- [x]` 记录进度，新开会话直接说“按 `SPEC.md` / `REPAIR-PLAN.md` 继续”即可无缝接力。
3. **高危环节严格人机分工**：机器人真机（L3–L4）与生产主机 Tier 3 变更（内核/驱动/引导/SSH/防火墙/存储/系统升级）均由 AI 输出 **4 要素清单（前置条件 / 执行命令 / 预期观测 / 中止或回滚预案）** 交人工确认或执行。

---

## License

[MIT](./LICENSE) © 2026 zhangtongming

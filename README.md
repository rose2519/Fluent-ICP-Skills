# Fluent-ICP-Skills

面向 **Ansys Fluent 2024 R2 · 2D 轴对称 ICP（感应耦合等离子体）** 的公开 Agent Skills 仓库。  
**技能：[`fluent-icp-workbench`](fluent-icp-workbench/SKILL.md)** —— 只读核验算例、按症状查 65 张故障卡、静态审查 UDF、连接 Fluent MCP / PyFluent、导航公开教程。

> 配套教程与故障手册：[Fluent-ICP-Learning-Lab](https://github.com/rose2519/Fluent-ICP-Learning-Lab)  
> 科研实现与版本记录（独立仓库）：`ICP-Plasma-Simulation-and-Power-Control-Toolkit`

## 立即使用

### 1. 安装到 Agent 的 skills 目录

把整个 `fluent-icp-workbench/` 文件夹复制到你所用 Agent 的 user skills 目录，保留目录名与 `SKILL.md`。以 Codex 为例（默认读取 `~/.codex/skills/`，Windows 为 `%USERPROFILE%\.codex\skills\`）：

```powershell
git clone https://github.com/rose2519/Fluent-ICP-Skills.git
New-Item -ItemType Directory -Force "$HOME\.codex\skills" | Out-Null
Copy-Item -Recurse -Force .\Fluent-ICP-Skills\fluent-icp-workbench "$HOME\.codex\skills\"
```

其他支持 skills 的客户端同理：把 `fluent-icp-workbench/` 放进它的 skills 目录，或把 skills 根目录指向本仓库（仓库根目录下的 `fluent-icp-workbench/` 即为技能目录）。

### 2. 直接说触发语

- “只读核验一下当前 C90 算例的功率、能量平衡和保护状态”
- “我改了 UDF，编译也成功了，为什么结果没变？”
- “功率到了 30 kW，温度怎么几乎不涨？”
- “出口净流量正常但大量回流，怎么看？”
- “Fluent MCP 连不上 / report_definitions 找不到怎么办？”
- “从零学 Fluent 2D 轴对称应该先看哪一页？”

技能默认 **只读**：不改科研原算例、不自动点火、不无人值守长跑；每条结论要求带证据标记（`[MCP]` / `[PyFluent]` / `[GUI/journal]` / `[CSV]` / `[static]` / `[未验证]`）。

## 这个技能能做什么

| 模式 | 场景 | 产出 |
|---|---|---|
| A 只读核验 | 检查会话身份、设置、四个功率口径、质量/能量平衡、出口回流、温度/电流/保护 | 按报告模板给出“通过 / 不通过 / 无法判定 + 证据表 + 未验证项” |
| B 症状定位 | 按报错或现象命中 65 张故障卡（ENV / GEO / BND / UDF / CONV / AUTO） | 卡片编号、最快检查、根因（区分实机证据与通用风险）、修复与验证 |
| C UDF 静态审查 | 编码/BOM、括号、`udf.h`、`DEFINE_*`、`dS[eqn]`、并行循环、`RP_HOST`、2π/单位、v1.3.0 保护清单 | `check_udf.py` 静态报告 + 人工核对清单 |
| D 教学导航 | 最小 2D 轴对称直管与教学 UDF 的设计值/解析值、公开教程链接 | 上手路径与期望值 |
| E 写入/续跑 | 仅在用户明确确认后，在副本上“改一项 → 读回 → 短跑 → 导出 → 核对” | 风险说明、停止条件、短跑验收 |

## 目录

```text
Fluent-ICP-Skills/
├── README.md
├── LICENSE                  # 代码 MIT / 文档 CC BY 4.0；不覆盖旧项目与第三方材料
├── THIRD_PARTY_NOTICES.md
└── fluent-icp-workbench/
    ├── SKILL.md             # 入口：四条硬规矩 + 五种模式分流
    ├── agents/              # 客户端显示名配置（通用 / OpenAI）
    ├── references/
    │   ├── power-audit-checklist.md   # 四功率口径、平衡公式、C90/v1.3.0 参照值
    │   ├── symptom-routing.md         # 65 张故障卡症状→最快检查路由
    │   ├── udf-notes.md               # v1.3.0 钩子/UDM/保护、单位与 2π、加载确认
    │   ├── mcp-pyfluent-notes.md      # Fluent MCP 0.8.0 / PyFluent 0.43.x 连接与排错
    │   └── learning-lab-map.md        # 公开教程索引与最小算例期望值
    ├── scripts/
    │   ├── check_udf.py     # UDF 静态检查（不编译）
    │   ├── units_energy.py  # 单位/解析值自检
    │   └── energy_balance.py# 质量/能量闭合核算
    └── assets/audit-report-template.md
```

## 离线自检（不需要 Fluent）

```powershell
cd fluent-icp-workbench
python scripts/units_energy.py --self-test
python scripts/check_udf.py C:\path\to\your_udf.c
python scripts/energy_balance.py --mdot-in 1e-4 --T-in 300 --mdot-out 1e-4 --T-out 796.8 --q-source 50
```

（示例可用学习仓库的 `examples/minimal-axisymmetric/udf/lesson_source.c` 试 `check_udf.py`。）

三个脚本只依赖 Python 标准库。`check_udf.py` 不是 C 编译器，编译结果仍以 Fluent 的 `.trn` 日志为准。

## 命名约定与后续技能

- 所有技能使用 `fluent-icp-` 前缀；当前为 `fluent-icp-workbench`（通用入口）。
- 规划中的专项：`fluent-icp-udf`、`fluent-icp-mcp`、`fluent-icp-chamber`、`fluent-icp-learning`。专项技能出现后，通用入口只负责分流与只读核验，细节放专项，避免重复。

## 边界与证据口径

- 适用基线：Fluent 2024 R2，2D 轴对称（2ddp），单计算进程；科研证据来自 `ICP-Plasma-Simulation-and-Power-Control-Toolkit` v1.3.0（tag `7fffa0c`）及后续单温研究记录。
- 教程中的最小算例与教学 UDF 为设计值/解析值，未在 Fluent 中实机逐屏复验；技能不会把它们说成实测结果。
- 不包含原始 Case/Data、DLL、私有物性表、`server-info`、令牌或本机绝对路径。

## 许可

- 新写的脚本与示例代码：MIT；新写的文档：CC BY 4.0。详见 [LICENSE](LICENSE)。
- 不覆盖任何未收录在本仓库中的旧项目文件、第三方软件、论文、产品手册或他人代码；排除清单见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
---
name: skill-lsy-e20-evo-pnl-attribution
description: Trace and reconcile AI trading workflow PnL across frozen source parameters, order intents, actual replay fills, positions, and cash ledgers using decision logs and standard-library evidence verification. Use when attributing trading workflow PnL discrepancies.
quantSkills:
  schema_version: "2.0.0"
  organization: quantskills
  organization_url: https://github.com/quantskills
  repository: skill-lsy-e20-evo-pnl-attribution
  repository_url: https://github.com/quantskills/skill-lsy-e20-evo-pnl-attribution
  project_type: skill
  license: GPL-3.0-only
  maintainer: LiangShuYuan / 沐泽
  catalog:
    category: "05"
    subcategory: 05.performance-attribution
  workflow:
    primary_stage: evaluation
    workflow_stages:
    - backtesting
    - evaluation
    - reporting
  tags:
  - pnl-attribution
  - decision-logs
  - backtrader
  - evo
  - audit-trail
  requires: []
  summary_zh: 从决策日志、源码参数、订单意图到实际成交与资金账目建立可复核证据链，定位 AI 交易流程的盈亏来源。
  summary_en: Traces AI trading workflow PnL across source parameters, order intents, replay fills, and cash ledgers with offline evidence verification.
  status: active
  validation_level: listed
  maintainer_type: community
  platforms:
  - cursor
  - claude-code
  - codex
  - hermes
  - openclaw
  interface:
    mode: natural-language
---

# 从决策日志定位AI交易流程的盈亏来源 (`skill-lsy-e20-evo-pnl-attribution`)

> **量枢院（LiangShuYuan）社区共创项目** · 期次：`LSY-04` · 任务编号：`LSY04-E20` · 成员作者：**沐泽**

## 定位与适用场景

- **中文简介**：从决策日志、源码参数、订单意图到实际成交与资金账目建立可复核证据链，定位 AI 交易流程的盈亏来源。
- **English Summary**: Traces AI trading workflow PnL across source parameters, order intents, replay fills, and cash ledgers with offline evidence verification.
- **触发与适用场景**：Trace and reconcile AI trading workflow PnL across frozen source parameters, order intents, actual replay fills, positions, and cash ledgers using decision logs and standard-library evidence verification. Use when attributing trading workflow PnL discrepancies.

## 仓库入口与结构

本仓库包含以下子模块/执行说明，运行时请以本根目录声明为统一入口并按需加载对应子说明：

- [`evo-pnl-attribution/SKILL.md`](evo-pnl-attribution/SKILL.md)

核心文档与证据入口：

- [`README.md`](README.md)
- [`README.en.md`](README.en.md)

主要目录：`evidence/`、`evo-pnl-attribution/`、`verification/`

## 多端运行时兼容（5 Runtimes）

| 运行时 | 加载入口 | 说明 |
|---|---|---|
| Claude Code | 根目录 `SKILL.md` | 直接读取声明、仓库文档与脚本目录 |
| Codex | 根目录 `SKILL.md` | 作为规范入口指导任务执行与复现 |
| Cursor | 根目录 `SKILL.md` | 结合仓库规则与脚本运行研究流程 |
| Hermes | 根目录 `SKILL.md` | 便携加载并遵守下方风险边界约束 |
| OpenClaw | 根目录 `SKILL.md` | 按声明的分类与工作流阶段调用 |

## 风险边界、社区声明与开源协议

- **数据来源（Data Source）**：Frozen strategy deployment scripts, archived execution receipts, and reconciliation bundles under `evidence/` and `evo-pnl-attribution/`.
- **核心假设（Assumptions）**：Logged order intents, simulated fill prices, and Backtrader broker accounting rules accurately capture the tested workflow mechanics.
- **关键参数（Parameters）**：Frozen RSI mechanism parameters (`task2_v093_rsi_study_plan.json`), holdout window boundaries, and single-variable ablation toggles.
- **适用限制（Limitations）**：Attribution applies to the documented frozen daily strategy replay; live microstructure slippage and partial fills are outside archived daily logs.
- **风险边界（Risk Boundary）**：Diagnostic forensic tool for auditing research strategy PnL sources; reconciled historical discrepancies do not imply live strategy profitability.
- **研究与教育用途 / 非投资建议**：本项目仅用于量化研究与教育学习，**不构成任何投资建议**、交易推荐或收益承诺；历史回测与样本分析不代表未来表现。
- **社区项目声明**：本项目为量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **沐泽** 贡献的 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：[GNU GPL-3.0-only](LICENSE)

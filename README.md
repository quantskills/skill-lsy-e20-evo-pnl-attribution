<!-- LIANGSHUYUAN:BADGE:START -->
<div align="center">

[![量枢院](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2&message=Quant+Pivot+Academy&color=0f172a&style=for-the-badge)](https://lsy.quant789.com/)
[![期次](https://img.shields.io/static/v1?label=%E6%9C%9F%E6%AC%A1&message=%E9%87%8F%E6%9E%A2%E9%99%A2%E5%9B%9B%E6%9C%9F&color=0e6ba8&style=for-the-badge)](https://github.com/quantskills/LiangShuYuan)
[![成员](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2%E6%88%90%E5%91%98&message=%E6%B2%90%E6%B3%BD&color=d97706&style=for-the-badge)](https://lsy.quant789.com/honors)

**🏛️ 量枢院（Quant Pivot Academy）共创成果** · **量枢院四期（2026年11月）** · 编号 `LSY04-E20` · 作者：**沐泽**

量枢院是 PandaAI 生态中的 AI 量化研究共建社区 · [🏛️ 量枢院官网](https://lsy.quant789.com/) · [🏆 公开荣誉榜](https://lsy.quant789.com/honors) · [📚 全部往期成果](https://github.com/quantskills/LiangShuYuan) · [🌐 三平台策略展厅](https://quantskills.github.io/LiangShuYuan/)

</div>

---
<!-- LIANGSHUYUAN:BADGE:END -->

简体中文 | [English](README.en.md)

# 题2 · EVO 盈亏归因 Skill

量枢院 TS202610208D7213，v0.9.3。阅读 `evo-pnl-attribution/SKILL.md` 和 `题2成果报告_v0.9.3.md`。推荐 Python 3.11。已归档证据的核验仅使用压缩包及标准库，程序会在临时目录复核：

```sh
python3 -B verify_evidence.py
```

核验应得到开发差额 -360 元、一次独立审查退修，保留集差额 -4,924 元、883 合约日及 12 份日账零残差。回执为 `more_evidence`。

| 内容 | 用途 |
| --- | --- |
| `evo-pnl-attribution/scripts/` | 源码参数核对、双边机制审查、成交反馈与单文件构建 |
| `evo-pnl-attribution/deployment/` | EVO 实际使用的开发入口、例示计划、冻结回放依赖、正式执行脚本与输入 |
| `evidence/开发_冻结原版A2511.zip` | 从原生冻结队列提取原回执及 A2511.DCE 单格的源码、数据与原版回放 |
| `evidence/开发_EVO原件.zip` | 实际计划、候选、作者/审查、退修、成交与日账 |
| `evidence/保留集_EVO原件.zip` | 旧行情盘点、独立审查、正式查询、六格两臂及原始账目 |
| `evidence/本地五轮与错误回归.json` 与 `历史错误原稿.json` | 历史稿错误与本地五轮反馈的验证记录 |
| `evidence/保留集_执行回执.json` | 作者项目实际 EVO 入口的完成回执与原件 ZIP 哈希 |

复跑开发实验时，将开发原版 ZIP 内的 `results/` 恢复至项目的 `reports/task2_full_history_cohort_20261117T145823249642Z/`。在项目根放置 r5 单文件入口、v0.9.0r3 运行包和 v0.9.3 计划，设置新的执行 ID。按照包内 Skill 的运行说明分会话使用。不改开发原件。

案例以原题2 EVO 项目演示，正式原件已锁定用于只读复核。缺审查、输入变更、账目异常、回放部分失败及修正耗尽时，退出并保留回执。

## 风险边界、社区声明与开源协议

- **数据来源**：Frozen strategy deployment scripts, archived execution receipts, and reconciliation bundles under `evidence/` and `evo-pnl-attribution/`.
- **核心假设**：Logged order intents, simulated fill prices, and Backtrader broker accounting rules accurately capture the tested workflow mechanics.
- **关键参数**：Frozen RSI mechanism parameters (`task2_v093_rsi_study_plan.json`), holdout window boundaries, and single-variable ablation toggles.
- **适用限制**：Attribution applies to the documented frozen daily strategy replay; live microstructure slippage and partial fills are outside archived daily logs.
- **风险边界**：Diagnostic forensic tool for auditing research strategy PnL sources; reconciled historical discrepancies do not imply live strategy profitability.
- **非投资建议声明**：本仓库内容仅用于量化研究与教育学习，**不构成任何投资建议**、交易要约或收益承诺；历史回测与样本研究不代表未来表现。
- **社区项目状态**：本项目由量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **沐泽** 共创贡献，属于 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：本项目采用 [GNU GPL-3.0-only](LICENSE) 开源协议。

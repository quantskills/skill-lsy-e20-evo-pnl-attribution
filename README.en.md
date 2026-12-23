[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **沐泽** · Program: Cohort 4 (LSY-04) (`LSY04-E20`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# EVO Trading Workflow PnL Attribution Skill

An audit-grade PnL attribution and evidence verification skill for frozen Backtrader (`TheStrategy`) workflows on PandaAI EVO (`evo-pnl-attribution/`). It builds a traceable chain from source parameters and order intents through replay fills, holdings, and economic cash ledgers, with a zero-dependency standard-library verifier (`verify_evidence.py`) that reproduces archived development and holdout reconciliation totals.

## Key Highlights

- Reconciles source parameters, order intent logs, replay fills, position records, and cash ledgers end to end.
- Ships with standalone standard-library verification (`python3 -B verify_evidence.py`) checking archived dev and holdout evidence.
- Preserves full audit trail including independent review revisions and frozen holdout execution receipts (`evidence/`).

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`SKILL.md`](SKILL.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Sub-module Entrypoints

- [`evo-pnl-attribution/SKILL.md`](evo-pnl-attribution/SKILL.md)

### Top-Level Files & Directories

- `evidence/`
- `evo-pnl-attribution/`
- `verification/`
- `.gitignore`
- `LICENSE`
- `manifest.json`
- `README.en.md`
- `README.md`
- `SKILL.md`
- `verify_evidence.py`
- `题2成果报告_v0.9.3.md`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `SKILL.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `SKILL.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `SKILL.md` | Reference root declaration alongside repository workflows |
| Hermes | `SKILL.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `SKILL.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: Frozen strategy deployment scripts, archived execution receipts, and reconciliation bundles under `evidence/` and `evo-pnl-attribution/`.
- **Assumptions**: Logged order intents, simulated fill prices, and Backtrader broker accounting rules accurately capture the tested workflow mechanics.
- **Parameters**: Frozen RSI mechanism parameters (`task2_v093_rsi_study_plan.json`), holdout window boundaries, and single-variable ablation toggles.
- **Limitations**: Attribution applies to the documented frozen daily strategy replay; live microstructure slippage and partial fills are outside archived daily logs.
- **Risk Boundary**: Diagnostic forensic tool for auditing research strategy PnL sources; reconciled historical discrepancies do not imply live strategy profitability.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **沐泽** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).

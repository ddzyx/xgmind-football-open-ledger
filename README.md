# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,252-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-04 22:30 UTC
- **Total Settled Matches**: **4,252**
- **Cumulative 1X2 Hit Rate**: **68.2%**
- **Cumulative Over/Under 2.5 Hit Rate**: **53.7%**
- **Cumulative Exact Score Hit Rate**: **20.1%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 116 | 73.3% | 56.9% | 25.9% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-04 | Championship | Sheffield Utd vs West Ham | `1-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261204-sheffield-utd-vs-west-ham/) |
| 2026-12-04 | La Liga | Alaves vs Espanyol | `2-2` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261204-alaves-vs-espanyol/) |
| 2026-12-04 | FA Cup | Wycombe vs Milton Keynes Dons | `0-2` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261204-wycombe-vs-milton-keynes-dons/) |
| 2026-12-04 | Ligue 1 | Toulouse vs Paris Saint Germain | `0-2` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261204-toulouse-vs-paris-saint-germain/) |
| 2026-12-04 | Serie A | Bologna vs AS Roma | `1-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261204-bologna-vs-as-roma/) |
| 2026-12-04 | FA Cup | Wimborne Town vs Bradford | `0-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261204-wimborne-town-vs-bradford/) |
| 2026-12-04 | Serie B | Pisa vs Sampdoria | `2-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261204-pisa-vs-sampdoria/) |
| 2026-12-04 | Bundesliga | Bayern München vs SC Paderborn 07 | `1-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261204-bayern-m-nchen-vs-sc-paderborn-07/) |
| 2026-12-04 | Ligue 2 | Montpellier vs Nantes | `1-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261204-montpellier-vs-nantes/) |
| 2026-12-04 | Ligue 2 | Grenoble vs Guingamp | `1-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261204-grenoble-vs-guingamp/) |
| 2026-12-04 | Ligue 2 | Dijon vs Sochaux | `0-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261204-dijon-vs-sochaux/) |
| 2026-12-04 | Ligue 2 | Clermont Foot vs Metz | `0-3` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261204-clermont-foot-vs-metz/) |
| 2026-12-04 | Ligue 2 | Boulogne vs PAU | `4-3` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261204-boulogne-vs-pau/) |
| 2026-12-04 | Ligue 2 | Annecy vs Laval | `3-3` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261204-annecy-vs-laval/) |
| 2026-12-04 | Eredivisie | Telstar vs Groningen | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261204-telstar-vs-groningen/) |

## Repository Files

- [`ledger/settled_predictions.csv`](ledger/settled_predictions.csv) — Full settled verification ledger in UTF-8 CSV format.
- [`ledger/summary.json`](ledger/summary.json) — Machine-readable summary metrics.
- `YYYY/MM/DD/en/*.json` & `*.md` — Individual pre-match briefings and post-match settlements synced in real time.

## Official Resources

- **Live Terminal**: https://xgmind.com/
- **Interactive Public Performance Ledger**: https://xgmind.com/performance/
- **Quantitative Methodology & Poisson Modeling**: https://xgmind.com/methodology/
- **Empirical Research Blog**: https://xgmind.com/blog/
- **Public Read-Only MCP Endpoint**: `https://xgmind.com/mcp`

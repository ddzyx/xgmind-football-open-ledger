# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,397-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-06 22:30 UTC
- **Total Settled Matches**: **4,397**
- **Cumulative 1X2 Hit Rate**: **68.1%**
- **Cumulative Over/Under 2.5 Hit Rate**: **54.0%**
- **Cumulative Exact Score Hit Rate**: **20.2%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 261 | 69.3% | 60.2% | 23.0% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-06 | Segunda División | Girona vs Valladolid | `2-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261206-girona-vs-valladolid/) |
| 2026-12-06 | Ligue 1 | Marseille vs Nice | `1-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261206-marseille-vs-nice/) |
| 2026-12-06 | Serie A | AC Milan vs Parma | `1-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261206-ac-milan-vs-parma/) |
| 2026-12-06 | Serie B | Virtus Entella vs Empoli | `1-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261206-virtus-entella-vs-empoli/) |
| 2026-12-06 | Eliteserien | Ham-Kam vs Sandefjord | `3-3` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261206-ham-kam-vs-sandefjord/) |
| 2026-12-06 | Primeira Liga | Estoril vs Guimaraes | `0-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261206-estoril-vs-guimaraes/) |
| 2026-12-06 | FA Cup | Plymouth Parkway vs Barnet | `0-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261206-plymouth-parkway-vs-barnet/) |
| 2026-12-06 | Segunda División | Sporting Gijon vs Granada CF | `0-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261206-sporting-gijon-vs-granada-cf/) |
| 2026-12-06 | Segunda División | AD Ceuta FC vs Albacete | `0-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261206-ad-ceuta-fc-vs-albacete/) |
| 2026-12-06 | La Liga | Getafe vs Valencia | `0-3` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261206-getafe-vs-valencia/) |
| 2026-12-06 | Major League Soccer | Charlotte vs FC Cincinnati | `3-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261206-charlotte-vs-fc-cincinnati/) |
| 2026-12-06 | Serie A | Juventus vs Udinese | `4-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261206-juventus-vs-udinese/) |
| 2026-12-06 | Bundesliga | SV Elversberg vs VfB Stuttgart | `5-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261206-sv-elversberg-vs-vfb-stuttgart/) |
| 2026-12-06 | Premier League | Tottenham vs Arsenal | `1-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261206-tottenham-vs-arsenal/) |
| 2026-12-06 | Serie B | Hellas Verona vs Palermo | `2-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261206-hellas-verona-vs-palermo/) |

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

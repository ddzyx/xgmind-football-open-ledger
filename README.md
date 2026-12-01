# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,155-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-01 22:30 UTC
- **Total Settled Matches**: **4,155**
- **Cumulative 1X2 Hit Rate**: **68.0%**
- **Cumulative Over/Under 2.5 Hit Rate**: **53.5%**
- **Cumulative Exact Score Hit Rate**: **20.0%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 21 | 57.1% | 52.4% | 14.3% |
| 2026-11 | 2,056 | 69.7% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-01 | Copa del Rey | Gimnástica Torrelavega vs Alaves | `0-2` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261201-gimn-stica-torrelavega-vs-alaves/) |
| 2026-12-01 | Copa del Rey | Numancia vs Athletic Club | `0-2` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261201-numancia-vs-athletic-club/) |
| 2026-12-01 | Copa del Rey | Extremadura 1924 vs Real Betis | `1-3` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261201-extremadura-1924-vs-real-betis/) |
| 2026-12-01 | Coppa Italia | Inter vs Genoa | `1-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261201-inter-vs-genoa/) |
| 2026-12-01 | Premier League | Coventry vs Ipswich | `2-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261201-coventry-vs-ipswich/) |
| 2026-12-01 | DFB Pokal | Borussia Mönchengladbach vs SV Darmstadt 98 | `1-2` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261201-borussia-m-nchengladbach-vs-sv-darmstadt-98/) |
| 2026-12-01 | DFB Pokal | Bayern München vs Hertha BSC | `6-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261201-bayern-m-nchen-vs-hertha-bsc/) |
| 2026-12-01 | Copa del Rey | Ponferradina vs FC Andorra | `0-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261201-ponferradina-vs-fc-andorra/) |
| 2026-12-01 | Copa del Rey | Albacete vs Las Palmas | `2-1` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261201-albacete-vs-las-palmas/) |
| 2026-12-01 | Copa del Rey | Huesca vs Girona | `2-3` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261201-huesca-vs-girona/) |
| 2026-12-01 | Copa del Rey | Reddis vs Racing Santander | `3-1` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261201-reddis-vs-racing-santander/) |
| 2026-12-01 | Copa del Rey | Antequera vs Levante | `2-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261201-antequera-vs-levante/) |
| 2026-12-01 | DFB Pokal | VfB Stuttgart vs Dynamo Dresden | `2-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261201-vfb-stuttgart-vs-dynamo-dresden/) |
| 2026-12-01 | DFB Pokal | Holstein Kiel vs 1. FC Köln | `5-2` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261201-holstein-kiel-vs-1-fc-k-ln/) |
| 2026-12-01 | Premier League | Al Kuwait vs Al Salmiyah | `2-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261120-al-kuwait-vs-al-salmiyah/) |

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

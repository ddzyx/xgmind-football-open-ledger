# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,734-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-18 22:30 UTC
- **Total Settled Matches**: **4,734**
- **Cumulative 1X2 Hit Rate**: **68.4%**
- **Cumulative Over/Under 2.5 Hit Rate**: **54.3%**
- **Cumulative Exact Score Hit Rate**: **20.3%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 598 | 71.2% | 59.4% | 22.6% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-18 | Coupe de France | Pontarlier vs Saint Etienne | `1-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261218-pontarlier-vs-saint-etienne/) |
| 2026-12-18 | Championship | West Brom vs Sheffield Utd | `2-0` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261218-west-brom-vs-sheffield-utd/) |
| 2026-12-18 | Coupe de France | Versailles vs Nantes | `3-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261218-versailles-vs-nantes/) |
| 2026-12-18 | Coupe de France | Stade Bordelais vs Lorient | `1-5` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261218-stade-bordelais-vs-lorient/) |
| 2026-12-18 | Coupe de France | Oberlauterbach vs Strasbourg | `0-8` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261218-oberlauterbach-vs-strasbourg/) |
| 2026-12-18 | Coupe de France | Clermont Foot vs RED Star FC 93 | `6-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261218-clermont-foot-vs-red-star-fc-93/) |
| 2026-12-18 | Coupe de France | Bayonne vs Angers | `3-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261218-bayonne-vs-angers/) |
| 2026-12-18 | Jupiler Pro League | Antwerp vs OH Leuven | `1-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261218-antwerp-vs-oh-leuven/) |
| 2026-12-18 | Serie A | Lecce vs Inter | `1-5` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261218-lecce-vs-inter/) |
| 2026-12-18 | Serie B | Hellas Verona vs Cremonese | `2-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261218-hellas-verona-vs-cremonese/) |
| 2026-12-18 | Bundesliga | Bayern München vs Werder Bremen | `2-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261218-bayern-m-nchen-vs-werder-bremen/) |
| 2026-12-18 | Eredivisie | Telstar vs Willem II | `2-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261218-telstar-vs-willem-ii/) |
| 2026-12-18 | 2. Bundesliga | 1. FC Nürnberg vs VfL Osnabrück | `2-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261218-1-fc-nurnberg-vs-vfl-osnabruck/) |
| 2026-12-18 | 2. Bundesliga | Energie Cottbus vs Holstein Kiel | `1-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261218-energie-cottbus-vs-holstein-kiel/) |
| 2026-12-18 | Serie A | Frosinone vs Lazio | `2-6` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261218-frosinone-vs-lazio/) |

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

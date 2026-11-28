# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,027-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-11-28 22:30 UTC
- **Total Settled Matches**: **4,027**
- **Cumulative 1X2 Hit Rate**: **68.0%**
- **Cumulative Over/Under 2.5 Hit Rate**: **53.5%**
- **Cumulative Exact Score Hit Rate**: **20.0%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-11 | 1,949 | 69.7% | 53.4% | 20.8% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-11-28 | CONMEBOL Libertadores | Palmeiras vs Estudiantes L.P. | `1-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261128-palmeiras-vs-estudiantes-l-p/) |
| 2026-11-28 | Segunda División | Valladolid vs Real Sociedad II | `3-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261128-valladolid-vs-real-sociedad-ii/) |
| 2026-11-28 | Eredivisie | Cambuur vs Sparta Rotterdam | `2-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261128-cambuur-vs-sparta-rotterdam/) |
| 2026-11-28 | La Liga | Real Madrid vs Alaves | `1-2` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261128-real-madrid-vs-alaves/) |
| 2026-11-28 | Jupiler Pro League | Lommel United vs Zulte Waregem | `0-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261128-lommel-united-vs-zulte-waregem/) |
| 2026-11-28 | Jupiler Pro League | Charleroi vs SK Beveren | `0-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261128-charleroi-vs-sk-beveren/) |
| 2026-11-28 | Ligue 1 | Paris Saint Germain vs Lorient | `2-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261128-paris-saint-germain-vs-lorient/) |
| 2026-11-28 | Ligue 1 | Nice vs Estac Troyes | `4-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261128-nice-vs-estac-troyes/) |
| 2026-11-28 | Ligue 1 | Le Mans vs Lille | `2-1` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261128-le-mans-vs-lille/) |
| 2026-11-28 | Ligue 1 | Le Havre vs Strasbourg | `1-3` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261128-le-havre-vs-strasbourg/) |
| 2026-11-28 | Serie A | Inter vs Genoa | `4-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261128-inter-vs-genoa/) |
| 2026-11-28 | Major League Soccer | Houston Dynamo vs San Jose Earthquakes | `3-2` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261128-houston-dynamo-vs-san-jose-earthquakes/) |
| 2026-11-28 | 2. Bundesliga | VfL Osnabrück vs Hannover 96 | `0-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261128-vfl-osnabruck-vs-hannover-96/) |
| 2026-11-28 | Coupe de France | Vannes vs Concarneau | `1-4` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261128-vannes-vs-concarneau/) |
| 2026-11-28 | Serie B | Palermo vs Benevento | `3-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261128-palermo-vs-benevento/) |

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

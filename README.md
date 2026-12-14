# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,671-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-14 22:30 UTC
- **Total Settled Matches**: **4,671**
- **Cumulative 1X2 Hit Rate**: **68.3%**
- **Cumulative Over/Under 2.5 Hit Rate**: **54.3%**
- **Cumulative Exact Score Hit Rate**: **20.3%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 535 | 70.5% | 59.8% | 22.6% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-13 | Primeira Liga | FC Porto vs Estrela | `3-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261213-fc-porto-vs-estrela/) |
| 2026-12-13 | Segunda División | Valladolid vs Tenerife | `2-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261213-valladolid-vs-tenerife/) |
| 2026-12-13 | La Liga | Real Madrid vs Osasuna | `5-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261213-real-madrid-vs-osasuna/) |
| 2026-12-13 | Ligue 1 | Lyon vs Marseille | `1-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261213-lyon-vs-marseille/) |
| 2026-12-13 | Serie A | Napoli vs AC Milan | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261213-napoli-vs-ac-milan/) |
| 2026-12-13 | Eredivisie | Ajax vs Cambuur | `2-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261213-ajax-vs-cambuur/) |
| 2026-12-13 | Premier League | Crystal Palace vs Manchester United | `2-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261213-crystal-palace-vs-manchester-united/) |
| 2026-12-13 | Serie B | Modena vs Catanzaro | `1-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261213-modena-vs-catanzaro/) |
| 2026-12-13 | Bundesliga | Werder Bremen vs Bayer Leverkusen | `0-3` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261213-werder-bremen-vs-bayer-leverkusen/) |
| 2026-12-13 | Jupiler Pro League | Gent vs St. Truiden | `2-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261213-gent-vs-st-truiden/) |
| 2026-12-13 | Primeira Liga | Guimaraes vs Alverca | `2-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261213-guimaraes-vs-alverca/) |
| 2026-12-13 | Segunda División | Mallorca vs Burgos | `1-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261213-mallorca-vs-burgos/) |
| 2026-12-13 | Segunda División | Cordoba vs Castellón | `1-4` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261213-cordoba-vs-castellón/) |
| 2026-12-13 | Jupiler Pro League | KV Mechelen vs Union St. Gilloise | `0-4` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261213-kv-mechelen-vs-union-st-gilloise/) |
| 2026-12-13 | La Liga | Real Sociedad vs Getafe | `2-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261213-real-sociedad-vs-getafe/) |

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

# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,339-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-05 22:30 UTC
- **Total Settled Matches**: **4,339**
- **Cumulative 1X2 Hit Rate**: **68.0%**
- **Cumulative Over/Under 2.5 Hit Rate**: **53.9%**
- **Cumulative Exact Score Hit Rate**: **20.1%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 203 | 68.5% | 61.1% | 22.7% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-05 | Segunda División | Tenerife vs Eldense | `1-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261205-tenerife-vs-eldense/) |
| 2026-12-05 | Eredivisie | Fortuna Sittard vs PEC Zwolle | `0-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261205-fortuna-sittard-vs-pec-zwolle/) |
| 2026-12-05 | La Liga | Barcelona vs Celta Vigo | `4-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261205-barcelona-vs-celta-vigo/) |
| 2026-12-05 | Premier League | Brentford vs Manchester City | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261205-brentford-vs-manchester-city/) |
| 2026-12-05 | Ligue 2 | Saint Etienne vs Nancy | `0-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261205-saint-etienne-vs-nancy/) |
| 2026-12-05 | Ligue 1 | Strasbourg vs Lorient | `0-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261205-strasbourg-vs-lorient/) |
| 2026-12-05 | Ligue 1 | Paris FC vs Le Mans | `0-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261205-paris-fc-vs-le-mans/) |
| 2026-12-05 | Ligue 1 | Monaco vs Angers | `2-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261205-monaco-vs-angers/) |
| 2026-12-05 | Ligue 1 | Lens vs Le Havre | `0-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261205-lens-vs-le-havre/) |
| 2026-12-05 | Serie A | Napoli vs Lecce | `0-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261205-napoli-vs-lecce/) |
| 2026-12-05 | 2. Bundesliga | Hannover 96 vs Hertha BSC | `3-3` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261205-hannover-96-vs-hertha-bsc/) |
| 2026-12-05 | Eredivisie | AZ Alkmaar vs PSV Eindhoven | `1-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261205-az-alkmaar-vs-psv-eindhoven/) |
| 2026-12-05 | Serie B | Juve Stabia vs Benevento | `2-1` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261205-juve-stabia-vs-benevento/) |
| 2026-12-05 | Primeira Liga | Santa Clara vs FC Porto | `2-2` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261205-santa-clara-vs-fc-porto/) |
| 2026-12-05 | Eredivisie | Sparta Rotterdam vs NEC Nijmegen | `0-3` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261205-sparta-rotterdam-vs-nec-nijmegen/) |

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

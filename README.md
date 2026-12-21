# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,878-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-21 22:30 UTC
- **Total Settled Matches**: **4,878**
- **Cumulative 1X2 Hit Rate**: **68.6%**
- **Cumulative Over/Under 2.5 Hit Rate**: **54.7%**
- **Cumulative Exact Score Hit Rate**: **20.2%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 742 | 71.6% | 60.6% | 21.6% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-21 | La Liga | Athletic Club vs Real Betis | `2-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261221-athletic-club-vs-real-betis/) |
| 2026-12-21 | Premier League | Chelsea vs Aston Villa | `0-2` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261221-chelsea-vs-aston-villa/) |
| 2026-12-21 | Segunda División | Celta de Vigo II vs Eldense | `1-3` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261221-celta-de-vigo-ii-vs-eldense/) |
| 2026-12-21 | Primeira Liga | Rio Ave vs Benfica | `2-5` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261221-rio-ave-vs-benfica/) |
| 2026-12-21 | Eliteserien | Ham-Kam vs Kongsvinger | `1-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261221-ham-kam-vs-kongsvinger/) |
| 2026-12-21 | Pro League | Al-Ittihad FC vs Al Shabab | `4-4` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261016-al-ittihad-fc-vs-al-shabab/) |
| 2026-12-21 | Pro League | Al Riyadh vs Al-Hilal Saudi FC | `0-4` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261016-al-riyadh-vs-al-hilal-saudi-fc/) |
| 2026-12-21 | A-League | Macarthur vs Central Coast Mariners | `2-3` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261221-macarthur-vs-central-coast-mariners/) |
| 2026-12-20 | Primeira Liga | Santa Clara vs Guimaraes | `1-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261220-santa-clara-vs-guimaraes/) |
| 2026-12-20 | Coupe de France | Lens vs Reipertswiller | `2-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261220-lens-vs-reipertswiller/) |
| 2026-12-20 | Segunda División | Castellón vs Granada CF | `1-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261220-castellón-vs-granada-cf/) |
| 2026-12-20 | La Liga | Deportivo La Coruna vs Real Madrid | `0-3` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261220-deportivo-la-coruna-vs-real-madrid/) |
| 2026-12-20 | Serie A | Atalanta vs Napoli | `2-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261220-atalanta-vs-napoli/) |
| 2026-12-20 | Eredivisie | PSV Eindhoven vs PEC Zwolle | `1-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261220-psv-eindhoven-vs-pec-zwolle/) |
| 2026-12-20 | Bundesliga | FC Schalke 04 vs Borussia Mönchengladbach | `2-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261220-fc-schalke-04-vs-borussia-m-nchengladbach/) |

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

# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,474-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-09 22:30 UTC
- **Total Settled Matches**: **4,474**
- **Cumulative 1X2 Hit Rate**: **68.2%**
- **Cumulative Over/Under 2.5 Hit Rate**: **54.1%**
- **Cumulative Exact Score Hit Rate**: **20.2%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 338 | 70.1% | 60.1% | 22.5% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-09 | Segunda División | Granada CF vs Tenerife | `0-2` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261209-granada-cf-vs-tenerife/) |
| 2026-12-09 | Segunda División | FC Andorra vs Mallorca | `1-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261209-fc-andorra-vs-mallorca/) |
| 2026-12-09 | Championship | Southampton vs Burnley | `1-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261209-southampton-vs-burnley/) |
| 2026-12-09 | UEFA Champions League | VfB Stuttgart vs Lille | `0-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261209-vfb-stuttgart-vs-lille/) |
| 2026-12-09 | UEFA Champions League | PSV Eindhoven vs Atletico Madrid | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261209-psv-eindhoven-vs-atletico-madrid/) |
| 2026-12-09 | UEFA Champions League | Liverpool vs FC Porto | `1-2` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261209-liverpool-vs-fc-porto/) |
| 2026-12-09 | UEFA Champions League | Lens vs Bodo/Glimt | `4-0` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261209-lens-vs-bodo-glimt/) |
| 2026-12-09 | UEFA Champions League | Lask Linz vs Fenerbahçe | `2-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261209-lask-linz-vs-fenerbah-e/) |
| 2026-12-09 | UEFA Champions League | Borussia Dortmund vs Inter | `2-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261209-borussia-dortmund-vs-inter/) |
| 2026-12-09 | UEFA Champions League | Arsenal vs Real Madrid | `2-4` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261209-arsenal-vs-real-madrid/) |
| 2026-12-09 | Championship | Preston vs Portsmouth | `0-1` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261209-preston-vs-portsmouth/) |
| 2026-12-09 | Championship | Lincoln vs Stoke City | `2-0` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261209-lincoln-vs-stoke-city/) |
| 2026-12-09 | Championship | Derby vs Bristol City | `3-0` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261209-derby-vs-bristol-city/) |
| 2026-12-09 | Serie B | Palermo vs Cremonese | `2-2` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261209-palermo-vs-cremonese/) |
| 2026-12-09 | Serie B | Empoli vs Sudtirol | `0-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261209-empoli-vs-sudtirol/) |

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

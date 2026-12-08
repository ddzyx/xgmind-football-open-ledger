# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,446-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-08 22:30 UTC
- **Total Settled Matches**: **4,446**
- **Cumulative 1X2 Hit Rate**: **68.2%**
- **Cumulative Over/Under 2.5 Hit Rate**: **54.0%**
- **Cumulative Exact Score Hit Rate**: **20.1%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 310 | 71.0% | 60.3% | 21.9% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-08 | Championship | West Ham vs Middlesbrough | `0-2` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261208-west-ham-vs-middlesbrough/) |
| 2026-12-08 | Championship | Birmingham vs Watford | `3-3` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261208-birmingham-vs-watford/) |
| 2026-12-08 | UEFA Champions League | Napoli vs Club Brugge KV | `2-1` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261208-napoli-vs-club-brugge-kv/) |
| 2026-12-08 | UEFA Champions League | Manchester United vs RB Leipzig | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261208-manchester-united-vs-rb-leipzig/) |
| 2026-12-08 | UEFA Champions League | Bayern München vs Slavia Praha | `3-5` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261208-bayern-m-nchen-vs-slavia-praha/) |
| 2026-12-08 | UEFA Champions League | Barcelona vs Manchester City | `2-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261208-barcelona-vs-manchester-city/) |
| 2026-12-08 | UEFA Champions League | Aston Villa vs Paris Saint Germain | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261208-aston-villa-vs-paris-saint-germain/) |
| 2026-12-08 | UEFA Champions League | AS Roma vs Sporting CP | `0-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261208-as-roma-vs-sporting-cp/) |
| 2026-12-08 | UEFA Champions League | AEK Athens FC vs Galatasaray | `3-3` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261208-aek-athens-fc-vs-galatasaray/) |
| 2026-12-08 | Championship | Wrexham vs Charlton | `2-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261208-wrexham-vs-charlton/) |
| 2026-12-08 | Championship | West Brom vs Cardiff | `1-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261208-west-brom-vs-cardiff/) |
| 2026-12-08 | Championship | Swansea vs Bolton | `1-2` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261208-swansea-vs-bolton/) |
| 2026-12-08 | Championship | QPR vs Wolves | `0-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261208-qpr-vs-wolves/) |
| 2026-12-08 | Championship | Millwall vs Sheffield Utd | `2-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261208-millwall-vs-sheffield-utd/) |
| 2026-12-08 | Championship | Blackburn vs Norwich | `2-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261208-blackburn-vs-norwich/) |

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

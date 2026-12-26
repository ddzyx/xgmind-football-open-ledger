# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,913-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-26 22:30 UTC
- **Total Settled Matches**: **4,913**
- **Cumulative 1X2 Hit Rate**: **68.5%**
- **Cumulative Over/Under 2.5 Hit Rate**: **54.7%**
- **Cumulative Exact Score Hit Rate**: **20.2%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 777 | 71.3% | 60.4% | 21.2% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-26 | Premier League | Newcastle vs Manchester City | `1-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261226-newcastle-vs-manchester-city/) |
| 2026-12-26 | Jupiler Pro League | Standard Liege vs Union St. Gilloise | `0-3` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261226-standard-liege-vs-union-st-gilloise/) |
| 2026-12-26 | Jupiler Pro League | RAAL La Louvière vs SK Beveren | `0-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261226-raal-la-louviere-vs-sk-beveren/) |
| 2026-12-26 | Premiership | Kilmarnock vs Rangers | `1-4` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261226-kilmarnock-vs-rangers/) |
| 2026-12-26 | Premier League | Hull City vs Liverpool | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261226-hull-city-vs-liverpool/) |
| 2026-12-26 | Jupiler Pro League | OH Leuven vs KVC Westerlo | `0-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261226-oh-leuven-vs-kvc-westerlo/) |
| 2026-12-26 | Serie B | Avellino vs Juve Stabia | `6-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261226-avellino-vs-juve-stabia/) |
| 2026-12-26 | Championship | Wolves vs Swansea | `2-2` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261226-wolves-vs-swansea/) |
| 2026-12-26 | Championship | West Ham vs Norwich | `1-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261226-west-ham-vs-norwich/) |
| 2026-12-26 | Championship | Stoke City vs Wrexham | `1-2` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261226-stoke-city-vs-wrexham/) |
| 2026-12-26 | Championship | QPR vs Bristol City | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261226-qpr-vs-bristol-city/) |
| 2026-12-26 | Championship | Preston vs Derby | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261226-preston-vs-derby/) |
| 2026-12-26 | Championship | Portsmouth vs Watford | `4-4` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261226-portsmouth-vs-watford/) |
| 2026-12-26 | Championship | Lincoln vs West Brom | `0-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261226-lincoln-vs-west-brom/) |
| 2026-12-26 | Championship | Charlton vs Southampton | `2-1` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261226-charlton-vs-southampton/) |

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

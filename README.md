# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,955-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-29 22:30 UTC
- **Total Settled Matches**: **4,955**
- **Cumulative 1X2 Hit Rate**: **68.5%**
- **Cumulative Over/Under 2.5 Hit Rate**: **54.6%**
- **Cumulative Exact Score Hit Rate**: **20.1%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 819 | 70.9% | 59.6% | 21.0% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-29 | Championship | Southampton vs West Ham | `0-3` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261229-southampton-vs-west-ham/) |
| 2026-12-29 | Premier League | Everton vs Manchester City | `0-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261229-everton-vs-manchester-city/) |
| 2026-12-29 | Championship | Birmingham vs Cardiff | `3-4` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261229-birmingham-vs-cardiff/) |
| 2026-12-29 | Championship | West Brom vs Preston | `0-6` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261229-west-brom-vs-preston/) |
| 2026-12-29 | Championship | Watford vs Wolves | `0-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261229-watford-vs-wolves/) |
| 2026-12-29 | Championship | Swansea vs QPR | `2-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261229-swansea-vs-qpr/) |
| 2026-12-29 | Championship | Norwich vs Charlton | `1-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261229-norwich-vs-charlton/) |
| 2026-12-29 | Championship | Millwall vs Portsmouth | `4-2` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261229-millwall-vs-portsmouth/) |
| 2026-12-29 | Championship | Middlesbrough vs Bolton | `3-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261229-middlesbrough-vs-bolton/) |
| 2026-12-29 | Championship | Derby vs Sheffield Utd | `2-2` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261229-derby-vs-sheffield-utd/) |
| 2026-12-29 | Championship | Burnley vs Lincoln | `1-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261229-burnley-vs-lincoln/) |
| 2026-12-29 | Championship | Bristol City vs Stoke City | `0-3` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261229-bristol-city-vs-stoke-city/) |
| 2026-12-29 | Premier League | Tottenham vs Brighton | `1-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261229-tottenham-vs-brighton/) |
| 2026-12-29 | Premier League | Hull City vs Leeds | `0-5` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261229-hull-city-vs-leeds/) |
| 2026-12-29 | Primeira Liga | Casa Pia vs Famalicao | `2-2` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261229-casa-pia-vs-famalicao/) |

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

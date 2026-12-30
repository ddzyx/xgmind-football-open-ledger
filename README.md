# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,970-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-30 22:30 UTC
- **Total Settled Matches**: **4,970**
- **Cumulative 1X2 Hit Rate**: **68.5%**
- **Cumulative Over/Under 2.5 Hit Rate**: **54.5%**
- **Cumulative Exact Score Hit Rate**: **20.2%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 834 | 71.1% | 59.4% | 21.1% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-30 | Primeira Liga | Estoril vs Alverca | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261230-estoril-vs-alverca/) |
| 2026-12-30 | Premier League | Ipswich vs Chelsea | `0-4` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261230-ipswich-vs-chelsea/) |
| 2026-12-30 | Premiership | ST Johnstone vs Heart Of Midlothian | `0-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261230-st-johnstone-vs-heart-of-midlothian/) |
| 2026-12-30 | Premiership | Rangers vs Dundee | `3-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261230-rangers-vs-dundee/) |
| 2026-12-30 | Premiership | Kilmarnock vs Falkirk | `2-1` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261230-kilmarnock-vs-falkirk/) |
| 2026-12-30 | Premiership | Hibernian vs ST Mirren | `1-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261230-hibernian-vs-st-mirren/) |
| 2026-12-30 | Premiership | Dundee Utd vs Celtic | `1-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261230-dundee-utd-vs-celtic/) |
| 2026-12-30 | Premiership | Aberdeen vs Motherwell | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261230-aberdeen-vs-motherwell/) |
| 2026-12-30 | Premier League | Newcastle vs Nottingham Forest | `2-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261230-newcastle-vs-nottingham-forest/) |
| 2026-12-30 | Premier League | Manchester United vs Sunderland | `2-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261230-manchester-united-vs-sunderland/) |
| 2026-12-30 | Premier League | Fulham vs Arsenal | `1-2` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261230-fulham-vs-arsenal/) |
| 2026-12-30 | Premier League | Crystal Palace vs Bournemouth | `0-2` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261230-crystal-palace-vs-bournemouth/) |
| 2026-12-30 | Premier League | Coventry vs Brentford | `1-3` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261230-coventry-vs-brentford/) |
| 2026-12-30 | A-League | Brisbane Roar vs Perth Glory | `1-3` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261230-brisbane-roar-vs-perth-glory/) |
| 2026-12-29 | Primeira Liga | Benfica vs Sporting CP | `3-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261229-benfica-vs-sporting-cp/) |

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

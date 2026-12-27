# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,934-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-27 22:30 UTC
- **Total Settled Matches**: **4,934**
- **Cumulative 1X2 Hit Rate**: **68.5%**
- **Cumulative Over/Under 2.5 Hit Rate**: **54.6%**
- **Cumulative Exact Score Hit Rate**: **20.1%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 798 | 71.1% | 59.9% | 21.1% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-27 | Premier League | Crystal Palace vs Arsenal | `1-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261227-crystal-palace-vs-arsenal/) |
| 2026-12-27 | Serie B | Sampdoria vs Hellas Verona | `2-3` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261227-sampdoria-vs-hellas-verona/) |
| 2026-12-27 | Jupiler Pro League | KV Mechelen vs Zulte Waregem | `2-1` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261227-kv-mechelen-vs-zulte-waregem/) |
| 2026-12-27 | Jupiler Pro League | Gent vs Antwerp | `3-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261227-gent-vs-antwerp/) |
| 2026-12-27 | Premier League | Manchester United vs Nottingham Forest | `2-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261227-manchester-united-vs-nottingham-forest/) |
| 2026-12-27 | Serie B | Cesena vs Pisa | `2-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261227-cesena-vs-pisa/) |
| 2026-12-27 | AFC Champions League Elite | Al-Nassr vs Al-Wasl FC | `1-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261227-al-nassr-vs-al-wasl-fc/) |
| 2026-12-27 | Primeira Liga | Santa Clara vs Estrela | `4-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261227-santa-clara-vs-estrela/) |
| 2026-12-27 | Jupiler Pro League | Genk vs Lommel United | `0-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261227-genk-vs-lommel-united/) |
| 2026-12-27 | Serie B | Sudtirol vs Carrarese | `0-3` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261227-sudtirol-vs-carrarese/) |
| 2026-12-27 | Serie B | Mantova vs Padova | `1-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261227-mantova-vs-padova/) |
| 2026-12-27 | Serie B | Virtus Entella vs Benevento | `1-0` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261227-virtus-entella-vs-benevento/) |
| 2026-12-27 | Serie B | Cremonese vs Ascoli | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261227-cremonese-vs-ascoli/) |
| 2026-12-27 | Serie B | Catanzaro vs Empoli | `0-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261227-catanzaro-vs-empoli/) |
| 2026-12-27 | Serie B | Arezzo vs Vicenza Virtus | `1-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261227-arezzo-vs-lr-vicenza/) |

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

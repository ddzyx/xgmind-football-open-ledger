# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,228-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-03 22:30 UTC
- **Total Settled Matches**: **4,228**
- **Cumulative 1X2 Hit Rate**: **68.1%**
- **Cumulative Over/Under 2.5 Hit Rate**: **53.7%**
- **Cumulative Exact Score Hit Rate**: **20.1%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 92 | 72.8% | 60.9% | 26.1% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-03 | Copa del Rey | Zaragoza vs Burgos | `5-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261203-zaragoza-vs-burgos/) |
| 2026-12-03 | Copa del Rey | Real Jaén vs Valencia | `0-2` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261203-real-ja-n-vs-valencia/) |
| 2026-12-03 | Copa del Rey | CD Coria vs Malaga | `0-2` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261203-cd-coria-vs-malaga/) |
| 2026-12-03 | Copa del Rey | Amorebieta vs Osasuna | `0-3` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261203-amorebieta-vs-osasuna/) |
| 2026-12-03 | Coppa Italia | Juventus vs Sassuolo | `2-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261203-juventus-vs-sassuolo/) |
| 2026-12-03 | Premier League | Tottenham vs Fulham | `1-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261203-tottenham-vs-fulham/) |
| 2026-12-03 | Allsvenskan | Varbergs BoIS FC vs Orgryte IS | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261203-varbergs-bois-fc-vs-orgryte-is/) |
| 2026-12-03 | Copa del Rey | Real Ávila vs Getafe | `1-0` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261203-real-vila-vs-getafe/) |
| 2026-12-03 | Copa del Rey | Atlético Paso vs Sevilla | `1-8` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261203-atl-tico-paso-vs-sevilla/) |
| 2026-12-03 | Pro League | Al-Hilal Saudi FC vs Al Diriyah | `3-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261203-al-hilal-saudi-fc-vs-al-diriyah/) |
| 2026-12-03 | Pro League | Al Taawon vs Abha | `2-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261203-al-taawon-vs-abha/) |
| 2026-12-03 | Pro League | Al Shabab vs Al-Ettifaq | `1-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261203-al-shabab-vs-al-ettifaq/) |
| 2026-12-03 | AFC Champions League Two | Phnom Penh Crown vs Gangwon FC | `0-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261203-phnom-penh-crown-vs-gangwon-fc/) |
| 2026-12-03 | AFC Champions League Two | Kitchee vs Kuching FA | `2-0` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261203-kitchee-vs-kuching-fa/) |
| 2026-12-03 | AFC Champions League Two | Shanghai Shenhua vs Svay Rieng | `1-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261203-shanghai-shenhua-vs-svay-rieng/) |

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

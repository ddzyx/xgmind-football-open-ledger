# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,687-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-16 22:30 UTC
- **Total Settled Matches**: **4,687**
- **Cumulative 1X2 Hit Rate**: **68.3%**
- **Cumulative Over/Under 2.5 Hit Rate**: **54.3%**
- **Cumulative Exact Score Hit Rate**: **20.3%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 551 | 70.6% | 59.7% | 23.0% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-16 | Copa del Rey | Sant Andreu vs Valencia | `1-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261216-sant-andreu-vs-valencia/) |
| 2026-12-16 | Copa del Rey | Rayo Majadahonda vs Osasuna | `2-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261216-rayo-majadahonda-vs-osasuna/) |
| 2026-12-16 | Copa del Rey | Mirandes vs Deportivo La Coruna | `1-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261216-mirandes-vs-deportivo-la-coruna/) |
| 2026-12-16 | Copa del Rey | Arosa vs Atletico Madrid | `0-5` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261216-arosa-vs-atletico-madrid/) |
| 2026-12-16 | League Cup | Liverpool vs Bournemouth | `4-2` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261216-liverpool-vs-bournemouth/) |
| 2026-12-16 | Coppa Italia | Napoli vs Fiorentina | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261216-napoli-vs-fiorentina/) |
| 2026-12-16 | League Cup | Crystal Palace vs Sunderland | `1-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261216-crystal-palace-vs-sunderland/) |
| 2026-12-16 | Copa del Rey | Reddis vs Real Sociedad | `1-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261216-reddis-vs-real-sociedad/) |
| 2026-12-16 | Copa del Rey | Girona vs Alaves | `0-3` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261216-girona-vs-alaves/) |
| 2026-12-16 | Copa del Rey | Castellón vs Albacete | `3-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261216-castellón-vs-albacete/) |
| 2026-12-16 | Pro League | Al-Fayha vs Al-Nassr | `2-4` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261216-al-fayha-vs-al-nassr/) |
| 2026-12-16 | FIFA Intercontinental Cup | Paris Saint Germain vs Mamelodi Sundowns | `2-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261216-paris-saint-germain-vs-mamelodi-sundowns/) |
| 2026-12-16 | Pro League | Al Shabab vs NEOM | `4-2` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261216-al-shabab-vs-neom/) |
| 2026-12-16 | Pro League | Al-Fateh vs Al Kholood | `1-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261216-al-fateh-vs-al-kholood/) |
| 2026-12-16 | J1 League | Kashima vs Machida Zelvia | `1-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261216-kashima-vs-machida-zelvia/) |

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

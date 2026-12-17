# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,713-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-17 22:30 UTC
- **Total Settled Matches**: **4,713**
- **Cumulative 1X2 Hit Rate**: **68.4%**
- **Cumulative Over/Under 2.5 Hit Rate**: **54.3%**
- **Cumulative Exact Score Hit Rate**: **20.3%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 577 | 71.2% | 59.6% | 23.1% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-17 | Copa del Rey | Real Ávila vs Real Madrid | `1-3` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261217-real-vila-vs-real-madrid/) |
| 2026-12-17 | Copa del Rey | Granada CF vs Athletic Club | `0-6` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261217-granada-cf-vs-athletic-club/) |
| 2026-12-17 | League Cup | Fleetwood Town vs Everton | `0-4` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261217-fleetwood-town-vs-everton/) |
| 2026-12-17 | UEFA Europa Conference League | Universitatea Craiova vs FC Copenhagen | `0-3` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261217-universitatea-craiova-vs-fc-copenhagen/) |
| 2026-12-17 | UEFA Europa Conference League | Twente vs Kairat Almaty | `1-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261217-twente-vs-kairat-almaty/) |
| 2026-12-17 | UEFA Europa Conference League | Panathinaikos vs Brighton | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261217-panathinaikos-vs-brighton/) |
| 2026-12-17 | UEFA Europa Conference League | Pafos vs Heart Of Midlothian | `0-2` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261217-pafos-vs-heart-of-midlothian/) |
| 2026-12-17 | UEFA Europa Conference League | FC Nordsjaelland vs KuPS | `5-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261217-fc-nordsjaelland-vs-kups/) |
| 2026-12-17 | UEFA Europa Conference League | Monaco vs Lincoln Red Imps FC | `6-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261217-monaco-vs-lincoln-red-imps-fc/) |
| 2026-12-17 | UEFA Europa Conference League | FC Midtjylland vs HNK Hajduk Split | `0-0` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261217-fc-midtjylland-vs-hnk-hajduk-split/) |
| 2026-12-17 | UEFA Europa Conference League | FC Lugano vs St. Truiden | `2-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261217-fc-lugano-vs-st-truiden/) |
| 2026-12-17 | UEFA Europa Conference League | Kauno Žalgiris vs SC Freiburg | `0-3` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261217-kauno-algiris-vs-sc-freiburg/) |
| 2026-12-17 | UEFA Europa Conference League | FK Jablonec vs Saburtalo | `1-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261217-fk-jablonec-vs-saburtalo/) |
| 2026-12-17 | UEFA Europa Conference League | Inter Club d'Escaldes vs Aarhus | `0-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261217-inter-club-d-escaldes-vs-aarhus/) |
| 2026-12-17 | UEFA Europa Conference League | Gent vs Brann | `2-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261217-gent-vs-brann/) |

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

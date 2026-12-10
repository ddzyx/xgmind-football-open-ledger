# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,513-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-10 22:30 UTC
- **Total Settled Matches**: **4,513**
- **Cumulative 1X2 Hit Rate**: **68.2%**
- **Cumulative Over/Under 2.5 Hit Rate**: **54.1%**
- **Cumulative Exact Score Hit Rate**: **20.1%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 377 | 70.3% | 59.7% | 21.8% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-10 | UEFA Europa Conference League | FC Thun vs Gent | `2-3` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261210-fc-thun-vs-gent/) |
| 2026-12-10 | UEFA Europa Conference League | St. Truiden vs Ajax | `2-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261210-st-truiden-vs-ajax/) |
| 2026-12-10 | UEFA Europa Conference League | Mjallby AIF vs Pafos | `0-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261210-mjallby-aif-vs-pafos/) |
| 2026-12-10 | UEFA Europa Conference League | Heart Of Midlothian vs Borac Banja Luka | `1-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261210-heart-of-midlothian-vs-borac-banja-luka/) |
| 2026-12-10 | UEFA Europa Conference League | HNK Hajduk Split vs FC Nordsjaelland | `0-4` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261210-hnk-hajduk-split-vs-fc-nordsjaelland/) |
| 2026-12-10 | UEFA Europa Conference League | Egnatia Rrogozhinë vs Kauno Žalgiris | `3-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261210-egnatia-rrogozhin-vs-kauno-algiris/) |
| 2026-12-10 | UEFA Europa Conference League | Brighton vs Monaco | `2-2` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261210-brighton-vs-monaco/) |
| 2026-12-10 | UEFA Europa Conference League | Aarhus vs Twente | `1-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261210-aarhus-vs-twente/) |
| 2026-12-10 | UEFA Europa League | Red Bull Salzburg vs Sparta Praha | `1-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261210-red-bull-salzburg-vs-sparta-praha/) |
| 2026-12-10 | UEFA Europa League | Real Sociedad vs Torreense | `3-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261210-real-sociedad-vs-torreense/) |
| 2026-12-10 | UEFA Europa League | Lyon vs Union St. Gilloise | `2-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261210-lyon-vs-union-st-gilloise/) |
| 2026-12-10 | UEFA Europa League | Levski Sofia vs Lillestrom | `3-3` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261210-levski-sofia-vs-lillestrom/) |
| 2026-12-10 | UEFA Europa League | Lech Poznan vs Ferencvarosi TC | `2-1` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261210-lech-poznan-vs-ferencvarosi-tc/) |
| 2026-12-10 | UEFA Europa League | Bournemouth vs Plzen | `2-3` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261210-bournemouth-vs-plzen/) |
| 2026-12-10 | UEFA Europa League | Benfica vs OFI | `6-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261210-benfica-vs-ofi/) |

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

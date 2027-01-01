# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,993-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2027-01-01 22:30 UTC
- **Total Settled Matches**: **4,993**
- **Cumulative 1X2 Hit Rate**: **68.5%**
- **Cumulative Over/Under 2.5 Hit Rate**: **54.7%**
- **Cumulative Exact Score Hit Rate**: **20.2%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2027-01 | 18 | 77.8% | 77.8% | 27.8% |
| 2026-12 | 839 | 70.9% | 59.6% | 21.1% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2027-01-01 | Premier League | Leeds vs Everton | `3-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20270101-leeds-vs-everton/) |
| 2027-01-01 | Championship | Burnley vs Sheffield Utd | `4-2` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20270101-burnley-vs-sheffield-utd/) |
| 2027-01-01 | Pro League | Al-Nassr vs Al-Hilal Saudi FC | `0-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261210-al-nassr-vs-al-hilal-saudi-fc/) |
| 2027-01-01 | Championship | Wrexham vs Bolton | `1-2` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20270101-wrexham-vs-bolton/) |
| 2027-01-01 | Championship | West Brom vs Stoke City | `1-0` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20270101-west-brom-vs-stoke-city/) |
| 2027-01-01 | Championship | Watford vs QPR | `0-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20270101-watford-vs-qpr/) |
| 2027-01-01 | Championship | Swansea vs Charlton | `3-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20270101-swansea-vs-charlton/) |
| 2027-01-01 | Championship | Southampton vs Cardiff | `2-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20270101-southampton-vs-cardiff/) |
| 2027-01-01 | Championship | Norwich vs Lincoln | `3-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20270101-norwich-vs-lincoln/) |
| 2027-01-01 | Championship | Middlesbrough vs Preston | `7-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20270101-middlesbrough-vs-preston/) |
| 2027-01-01 | Championship | Derby vs Blackburn | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20270101-derby-vs-blackburn/) |
| 2027-01-01 | Championship | Bristol City vs West Ham | `1-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20270101-bristol-city-vs-west-ham/) |
| 2027-01-01 | Championship | Birmingham vs Portsmouth | `2-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20270101-birmingham-vs-portsmouth/) |
| 2027-01-01 | Pro League | NEOM vs Al-Ahli Jeddah | `2-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261210-neom-vs-al-ahli-jeddah/) |
| 2027-01-01 | Pro League | Abha vs Al-Fateh | `2-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261210-abha-vs-al-fateh/) |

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

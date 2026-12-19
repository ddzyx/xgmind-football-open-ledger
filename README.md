# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,816-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-19 22:30 UTC
- **Total Settled Matches**: **4,816**
- **Cumulative 1X2 Hit Rate**: **68.4%**
- **Cumulative Over/Under 2.5 Hit Rate**: **54.5%**
- **Cumulative Exact Score Hit Rate**: **20.2%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 680 | 70.7% | 60.3% | 21.8% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-19 | Coupe de France | Saint-Pierre Milizac vs Paris Saint Germain | `0-6` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261219-saint-pierre-milizac-vs-paris-saint-germain/) |
| 2026-12-19 | Segunda División | Almeria vs Valladolid | `1-3` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261219-almeria-vs-valladolid/) |
| 2026-12-19 | Eredivisie | Utrecht vs Heerenveen | `0-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261219-utrecht-vs-heerenveen/) |
| 2026-12-19 | La Liga | Barcelona vs Real Sociedad | `3-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261219-barcelona-vs-real-sociedad/) |
| 2026-12-19 | Jupiler Pro League | Lommel United vs RAAL La Louvière | `3-3` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261219-lommel-united-vs-raal-la-louviere/) |
| 2026-12-19 | Jupiler Pro League | Charleroi vs Genk | `2-3` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261219-charleroi-vs-genk/) |
| 2026-12-19 | Serie A | AS Roma vs Juventus | `0-3` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261219-as-roma-vs-juventus/) |
| 2026-12-19 | 2. Bundesliga | VfL Bochum vs 1. FC Magdeburg | `2-3` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261219-vfl-bochum-vs-1-fc-magdeburg/) |
| 2026-12-19 | Serie B | Ascoli vs Modena | `0-2` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261219-ascoli-vs-modena/) |
| 2026-12-19 | Primeira Liga | Alverca vs GIL Vicente | `0-1` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261219-alverca-vs-gil-vicente/) |
| 2026-12-19 | Eredivisie | Fortuna Sittard vs Sparta Rotterdam | `1-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261219-fortuna-sittard-vs-sparta-rotterdam/) |
| 2026-12-19 | Segunda División | Real Sociedad II vs Cordoba | `2-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261219-real-sociedad-ii-vs-cordoba/) |
| 2026-12-19 | Segunda División | Burgos vs Girona | `3-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261219-burgos-vs-girona/) |
| 2026-12-19 | Bundesliga | RB Leipzig vs Borussia Dortmund | `2-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261219-rb-leipzig-vs-borussia-dortmund/) |
| 2026-12-19 | La Liga | Osasuna vs Villarreal | `1-3` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261219-osasuna-vs-villarreal/) |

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

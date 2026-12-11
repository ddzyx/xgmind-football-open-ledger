# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,534-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-11 22:30 UTC
- **Total Settled Matches**: **4,534**
- **Cumulative 1X2 Hit Rate**: **68.2%**
- **Cumulative Over/Under 2.5 Hit Rate**: **54.1%**
- **Cumulative Exact Score Hit Rate**: **20.1%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 398 | 69.6% | 59.5% | 21.4% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-11 | Primeira Liga | Academico Viseu vs Arouca | `1-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261211-academico-viseu-vs-arouca/) |
| 2026-12-11 | Championship | Bolton vs Wrexham | `1-0` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261211-bolton-vs-wrexham/) |
| 2026-12-11 | La Liga | Elche vs Sevilla | `0-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261211-elche-vs-sevilla/) |
| 2026-12-11 | Jupiler Pro League | Genk vs OH Leuven | `0-2` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261211-genk-vs-oh-leuven/) |
| 2026-12-11 | Ligue 1 | Auxerre vs Toulouse | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261211-auxerre-vs-toulouse/) |
| 2026-12-11 | Serie A | Udinese vs Frosinone | `2-3` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261211-udinese-vs-frosinone/) |
| 2026-12-11 | Segunda División | Almeria vs Albacete | `3-3` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261211-almeria-vs-albacete/) |
| 2026-12-11 | Bundesliga | Hamburger SV vs FC Schalke 04 | `1-3` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261211-hamburger-sv-vs-fc-schalke-04/) |
| 2026-12-11 | Ligue 2 | Nantes vs Annecy | `2-2` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261211-nantes-vs-annecy/) |
| 2026-12-11 | Ligue 2 | Nancy vs Clermont Foot | `1-1` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261211-nancy-vs-clermont-foot/) |
| 2026-12-11 | Ligue 2 | Laval vs Dunkerque | `2-4` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261211-laval-vs-dunkerque/) |
| 2026-12-11 | Ligue 2 | Guingamp vs Dijon | `0-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261211-guingamp-vs-dijon/) |
| 2026-12-11 | Ligue 2 | Boulogne vs Rodez | `3-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261211-boulogne-vs-rodez/) |
| 2026-12-11 | Pro League | Al-Ittihad FC vs Al-Ahli Jeddah | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261211-al-ittihad-fc-vs-al-ahli-jeddah/) |
| 2026-12-11 | 2. Bundesliga | 1. FC Magdeburg vs 1. FC Nürnberg | `1-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261211-1-fc-magdeburg-vs-1-fc-nurnberg/) |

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

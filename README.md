# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,117-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-11-29 22:30 UTC
- **Total Settled Matches**: **4,117**
- **Cumulative 1X2 Hit Rate**: **68.0%**
- **Cumulative Over/Under 2.5 Hit Rate**: **53.5%**
- **Cumulative Exact Score Hit Rate**: **20.0%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-11 | 2,039 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-11-29 | Liga Profesional Argentina | Rosario Central vs Barracas Central | `2-2` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261129-rosario-central-vs-barracas-central/) |
| 2026-11-29 | Segunda División | Almeria vs Sporting Gijon | `1-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261129-almeria-vs-sporting-gijon/) |
| 2026-11-29 | La Liga | Real Sociedad vs Sevilla | `2-4` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261129-real-sociedad-vs-sevilla/) |
| 2026-11-29 | Ligue 1 | Lyon vs Monaco | `1-3` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261129-lyon-vs-monaco/) |
| 2026-11-29 | Serie A | Como vs Juventus | `3-0` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261129-como-vs-juventus/) |
| 2026-11-29 | Eredivisie | NEC Nijmegen vs Twente | `0-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261129-nec-nijmegen-vs-twente/) |
| 2026-11-29 | Serie A | Vitoria vs Santos | `2-3` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261129-vitoria-vs-santos/) |
| 2026-11-29 | Serie A | Coritiba vs Flamengo | `2-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261129-coritiba-vs-flamengo/) |
| 2026-11-29 | Serie B | Arezzo vs Pisa | `1-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261129-arezzo-vs-pisa/) |
| 2026-11-29 | Bundesliga | Borussia Dortmund vs Bayer Leverkusen | `1-2` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261129-borussia-dortmund-vs-bayer-leverkusen/) |
| 2026-11-29 | Jupiler Pro League | Union St. Gilloise vs Gent | `3-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261129-union-st-gilloise-vs-gent/) |
| 2026-11-29 | Eliteserien | Viking vs Valerenga | `7-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261129-viking-vs-valerenga/) |
| 2026-11-29 | Primeira Liga | GIL Vicente vs Estoril | `4-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261129-gil-vicente-vs-estoril/) |
| 2026-11-29 | Segunda División | Cadiz vs Cordoba | `1-3` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261129-cadiz-vs-cordoba/) |
| 2026-11-29 | Jupiler Pro League | Standard Liege vs Club Brugge KV | `3-1` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261129-standard-liege-vs-club-brugge-kv/) |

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

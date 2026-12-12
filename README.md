# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,604-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-12 22:30 UTC
- **Total Settled Matches**: **4,604**
- **Cumulative 1X2 Hit Rate**: **68.1%**
- **Cumulative Over/Under 2.5 Hit Rate**: **54.1%**
- **Cumulative Exact Score Hit Rate**: **20.2%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 468 | 69.2% | 58.5% | 22.2% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-12 | Segunda División | Las Palmas vs Celta de Vigo II | `1-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261212-las-palmas-vs-celta-de-vigo-ii/) |
| 2026-12-12 | Eredivisie | PEC Zwolle vs Excelsior | `0-2` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261212-pec-zwolle-vs-excelsior/) |
| 2026-12-12 | La Liga | Real Betis vs Racing Santander | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261212-real-betis-vs-racing-santander/) |
| 2026-12-12 | Jupiler Pro League | Zulte Waregem vs Standard Liege | `4-2` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261212-zulte-waregem-vs-standard-liege/) |
| 2026-12-12 | Jupiler Pro League | SK Beveren vs Cercle Brugge | `3-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261212-sk-beveren-vs-cercle-brugge/) |
| 2026-12-12 | Ligue 1 | Nice vs Lens | `1-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261212-nice-vs-lens/) |
| 2026-12-12 | Ligue 1 | Le Havre vs Le Mans | `2-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261212-le-havre-vs-le-mans/) |
| 2026-12-12 | Ligue 1 | Stade Brestois 29 vs Estac Troyes | `0-1` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261212-stade-brestois-29-vs-estac-troyes/) |
| 2026-12-12 | Ligue 1 | Angers vs Strasbourg | `1-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261212-angers-vs-strasbourg/) |
| 2026-12-12 | Serie A | Como vs Bologna | `2-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261212-como-vs-bologna/) |
| 2026-12-12 | 2. Bundesliga | Dynamo Dresden vs Energie Cottbus | `3-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261212-dynamo-dresden-vs-energie-cottbus/) |
| 2026-12-12 | Ligue 2 | Metz vs Reims | `1-2` | ❌ | ✅ | [Audit](https://xgmind.com/matches/20261212-metz-vs-reims/) |
| 2026-12-12 | Serie B | Sampdoria vs Vicenza Virtus | `2-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261212-sampdoria-vs-lr-vicenza/) |
| 2026-12-12 | Primeira Liga | Maritimo vs Rio Ave | `1-2` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261212-maritimo-vs-rio-ave/) |
| 2026-12-12 | Eredivisie | Heerenveen vs GO Ahead Eagles | `3-0` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261212-heerenveen-vs-go-ahead-eagles/) |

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

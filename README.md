# XG Mind — Open Football Forecast Ledger & Audit

[![Website](https://img.shields.io/badge/Terminal-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Settled%20Matches-4,419-blue)](https://xgmind.com/performance/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://xgmind.com/mcp)
[![XG Mind MCP connector](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xgmind/xg-mind-football-mcp)

> **Compiled from pre-match timestamped briefings and post-match official results by [XG Mind](https://xgmind.com/).**

This repository is updated daily with XG Mind's public, non-retrospective match forecast verification ledger across 30+ football competitions. Pre-match reports are locked before kickoff and automatically settled after full-time without selective deletion.

- **Last Updated (UTC)**: 2026-12-07 22:30 UTC
- **Total Settled Matches**: **4,419**
- **Cumulative 1X2 Hit Rate**: **68.2%**
- **Cumulative Over/Under 2.5 Hit Rate**: **54.0%**
- **Cumulative Exact Score Hit Rate**: **20.2%**

## Monthly Verification Breakdown

| Month | Settled Matches | 1X2 Hit Rate | O/U 2.5 Hit Rate | Exact Score Rate |
| :--- | ---: | ---: | ---: | ---: |
| 2026-12 | 283 | 70.7% | 59.7% | 23.0% |
| 2026-11 | 2,058 | 69.6% | 53.5% | 20.6% |
| 2026-10 | 2,046 | 66.1% | 53.7% | 19.0% |
| 2026-09 | 32 | 84.4% | 50.0% | 43.8% |

## Latest 15 Settled Fixtures

| Date | Competition | Matchup | FT Score | 1X2 | O/U | Briefing |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 2026-12-07 | Premiership | Hibernian vs Rangers | `1-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261207-hibernian-vs-rangers/) |
| 2026-12-07 | La Liga | Sevilla vs Malaga | `6-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261207-sevilla-vs-malaga/) |
| 2026-12-07 | Ligue 2 | Rodez vs Reims | `0-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261207-rodez-vs-reims/) |
| 2026-12-07 | Serie A | Fiorentina vs Cagliari | `3-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261207-fiorentina-vs-cagliari/) |
| 2026-12-07 | FA Cup | Guiseley AFC vs Notts County | `2-4` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261207-guiseley-afc-vs-notts-county/) |
| 2026-12-07 | AFC Champions League Elite | Al Sadd vs Al Quwa Al Jawiya | `6-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261207-al-sadd-vs-al-quwa-al-jawiya/) |
| 2026-12-07 | AFC Champions League Elite | Al-Hilal Saudi FC vs Al Ain | `1-0` | ❌ | ❌ | [Audit](https://xgmind.com/matches/20261207-al-hilal-saudi-fc-vs-al-ain/) |
| 2026-12-07 | AFC Champions League Elite | Esteghlal FC vs Neftchi | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261207-esteghlal-fc-vs-neftchi/) |
| 2026-12-07 | Segunda División | Cordoba vs Las Palmas | `4-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261207-cordoba-vs-las-palmas/) |
| 2026-12-07 | Serie A | Venezia vs Sassuolo | `2-1` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261207-venezia-vs-sassuolo/) |
| 2026-12-07 | AFC Champions League Elite | Al-Wasl FC vs Al-Ittihad FC | `4-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261207-al-wasl-fc-vs-al-ittihad-fc/) |
| 2026-12-07 | AFC Champions League Elite | Al-Qadisiyah FC vs Al Shamal | `3-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261207-al-qadisiyah-fc-vs-al-shamal/) |
| 2026-12-07 | Segunda División | Burgos vs Cadiz | `4-3` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261207-burgos-vs-cadiz/) |
| 2026-12-07 | AFC Champions League Elite | Pakhtakor vs Tractor Sazi | `3-2` | ✅ | ✅ | [Audit](https://xgmind.com/matches/20261207-pakhtakor-vs-tractor-sazi/) |
| 2026-12-07 | Pro League | Abha vs Al Kholood | `1-1` | ✅ | ❌ | [Audit](https://xgmind.com/matches/20261019-abha-vs-al-kholood/) |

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

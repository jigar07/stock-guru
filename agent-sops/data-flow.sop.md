# SOP — Data Flow Reference (Cross-Cutting)

**Purpose**: Single reference for how data flows through the entire stock-guru system. Read this when debugging, extending, or understanding persistence.

## Data Sources

| Source | Used By | Rate Limit | Auth |
|---|---|---|---|
| yfinance | All agents | ~2000 req/hr | None (free) |
| NSE JSON API | Options chain | Unknown | None |
| Screener.in | CANSLIM validation | Light | None |
| Finviz | CANSLIM validation (US) | Light | None |

## Persistence Map

| Data | Agent | Persistent? | Location |
|---|---|---|---|
| OHLCV price data | TA, CANSLIM | ❌ in-memory | Fetched fresh each run |
| TA signals/verdicts | TA | ✅ CSV | `technical-analysis-screener/output/` |
| MTF merge results | TA | ✅ CSV + log | `technical-analysis-screener/output/` |
| Backtest results (TA) | TA | ✅ CSV | `technical-analysis-screener/output/` |
| Option chain snapshot | Options | Optional | `options-strategy-agent/output/*.json` |
| Strategy verdicts | Options | ✅ CSV | `options-strategy-agent/output/` |
| Positions | Options | ✅ YAML | `options-strategy-agent/data/positions/` |
| Alerts | Options | ✅ log + md | `options-strategy-agent/data/alerts.log` |
| Greeks | Options | ❌ computed | In-memory per call |
| CANSLIM scores | CANSLIM | ✅ md + json + html | `canslim-screener/reports/` |
| 52W high lists | CANSLIM | ✅ md | `canslim-screener/52weeksHigh/` |
| Guru results | Guru | ✅ md | `guru-screener/reports/` |
| Daily briefs | Orchestrator | ✅ md | `daily_briefs/<date>/` |
| Weekly briefs | Orchestrator | ✅ md | `weekly_briefs/<date>/` |
| Weekly reports | Orchestrator | ✅ md | `weekly_reports/<date>/` |

## Module Architecture (TA Screener)

```
screener.py (CLI, orchestration)
  ├── config.py        Constants, weights, thresholds (pure)
  ├── universe.py      Index → ticker list (reads YAML)
  ├── fetcher.py       yfinance fetch + resample (network I/O, NEVER writes disk)
  ├── features.py      TA primitives (PURE functions)
  ├── decision.py      Scoring → verdict (pure)
  ├── trade.py         Entry/SL/target calculation (pure)
  └── output.py        Terminal print + CSV append (ONLY writer)
```

**Invariant**: only `output.py` and `backtest.py` write to disk.

## Module Architecture (Options Agent)

```
agent.py (CLI, dispatch)
  ├── config.py        Strategy params, thresholds
  ├── regime.py        VIX + trend → regime classification
  ├── chain.py         Option chain fetch + analysis (PCR, max pain, OI)
  ├── strategies.py    9 strategy definitions + selection logic
  ├── greeks.py        BSM pricing, delta/gamma/theta/vega
  ├── selector.py      Regime → strategy matching
  ├── positions.py     YAML position CRUD
  ├── monitor.py       Position tracking + alert logic
  ├── adjustments.py   Adjustment trigger detection
  ├── notify.py        Telegram push (URGENT/WARN)
  └── output.py        CSV + terminal formatting
```

## Module Architecture (CANSLIM)

```
screener.py (CLI, orchestration)
  ├── config.py           Market configs, thresholds, verdict bands
  ├── data_client.py      yfinance wrapper (no API key needed)
  ├── ticker_resolver.py  Bare name → full ticker resolution
  ├── calculators/        7 modules (c,a,n,s,l,i,m)_calculator.py
  ├── scorer.py           Weighted composite scoring
  ├── validator.py        Cross-check vs scraped data
  ├── report.py           Markdown + HTML + JSON output
  └── scrapers/           finviz.py, screener_in.py
```

## Module Architecture (Guru)

```
screen.py (CLI)
  ├── metrics.py       GuruMetrics dataclass + yfinance fetch (wraps CANSLIM data_client)
  ├── ranking.py       Cross-sectional ranking (percentile, decile, top_n)
  ├── base.py          Shared result types
  └── presets/         One module per strategy with run() function
      ├── graham_defensive.py
      ├── buffett_quality.py
      ├── lynch_garp.py
      ├── cornerstone_growth.py
      ├── cornerstone_value.py
      ├── magic_formula.py
      ├── piotroski_fscore.py
      └── value_composite.py
```

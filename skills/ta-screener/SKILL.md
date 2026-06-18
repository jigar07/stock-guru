name: ta-screener
description: |
  Multi-timeframe Technical Analysis screener for Indian/global equities.
  Trigger on: "screen NIFTY50", "analyze RELIANCE", "buy zone scan",
  "ta scan <index>", "daily breakouts in <index>", "what is the view on <stock>",
  "backtest <index>". Timeframes: 5m, 15m, 75m, 1h, 1d, 1w, 1mo.
  Emits BUY/SELL/ZONE verdicts with entry, SL, T1 (2R), T2 (3R), trailing SL (1.6R).

# Technical Analysis Screener

## Location

```
~/Documents/stock-guru/runtime/technical-analysis-screener/
```

## Setup

```bash
cd ~/Documents/stock-guru/runtime/technical-analysis-screener
source .venv/bin/activate
```

## Entry Points

### Index Scan (primary)
```bash
python scripts/screener.py --index NIFTY50 --tf 1d
python scripts/screener.py --index NIFTYNXT50 --tf 1w
python scripts/screener.py --index NIFTY_UNIVERSE --tf 1d  # broad scan
```

### Single Stock
```bash
python scripts/screener.py --stocks RELIANCE TATASTEEL --tf 1d
```

### Multi-Timeframe Merge
```bash
python scripts/mtf.py --index NIFTY50  # daily + weekly alignment
```

### Backtest
```bash
python scripts/backtest.py --index NIFTY50 --tf 1d --start 2025-06-01 --end 2026-01-01
python scripts/backtest_analyze.py output/backtest_*.csv
```

## Output

- Terminal: ranked table (BUY zone / SELL zone / WATCHLIST)
- CSV: `output/YYYY_MM_<INDEX>_<timeframe>.csv`
- MTF: `output/<date>_<INDEX>_weekly_mtf.log`

## Scoring System

34 rules across: trend (ADX-gated), S/R levels, RSI divergence, EMA alignment,
chart patterns (flag/triangle/HS/double), 18 candle patterns, volume, breakout freshness.

Score range: -10 to +10. Verdict thresholds:
- **BUY**: score >= +4 (strong) or >= +3 (moderate with confluence)
- **SELL**: score <= -4 (strong) or <= -3 (moderate)
- **ZONE**: score +2 to +3 or -2 to -3 (approaching, needs confirmation)
- **NEUTRAL**: -1 to +1

## Trade Plan (for BUY/SELL verdicts)

| Field | Calculation |
|---|---|
| Entry | Current close (or breakout level) |
| SL | Nearest S/R level beyond 1 ATR |
| T1 | Entry ± 2×(Entry−SL) — 2R reward |
| T2 | Entry ± 3×(Entry−SL) — 3R reward |
| Trail SL | Entry ± 1.6×(Entry−SL) — lock after T1 hit |

## Key Configuration

- `scripts/config.py` — scoring weights, verdict thresholds, CSV paths
- `data/indices.yaml` — universe definitions (add new indices here)

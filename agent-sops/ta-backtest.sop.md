# SOP — TA Backtest

**Triggered when**: "backtest <INDEX>", "test TA strategy on <INDEX>", "historical performance"

## Input
- Index name
- Timeframe (default: 1d)
- Date range (default: last 6 months)

## Steps

### Step 1 — Run Backtest
```bash
cd ~/Documents/stock-guru/runtime/technical-analysis-screener
source .venv/bin/activate
python scripts/backtest.py --index <INDEX> --tf <TF> --start <YYYY-MM-DD> --end <YYYY-MM-DD>
```

### Step 2 — Analyze Results
```bash
python scripts/backtest_analyze.py output/backtest_<INDEX>_<TF>_<start>_<end>.csv
```

### Step 3 — Present Metrics
- Win rate, average R-multiple, profit factor
- Best/worst trades
- Drawdown analysis
- Verdict accuracy by score bucket

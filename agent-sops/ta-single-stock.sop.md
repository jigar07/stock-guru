# SOP — TA Single Stock Analysis

**Triggered when**: "analyze <stock> chart", "view on <stock>", "TA for <stock>"

## Input
- Stock ticker(s) (1-3 stocks)
- Timeframe (default: 1d)

## Output
- Detailed verdict with full confluence breakdown
- Trade plan (if BUY/SELL)
- Key support/resistance levels

## Steps

### Step 1 — Run Analysis
```bash
cd ~/Documents/stock-guru/runtime/technical-analysis-screener
source .venv/bin/activate
python scripts/screener.py --stocks <TICKER1> [TICKER2] --tf <TF>
```

### Step 2 — Present Detailed View
For each stock:
- Verdict + score
- All contributing confluences (trend, S/R, RSI, patterns, candles, volume)
- Key levels (support below, resistance above)
- Trade plan with R-multiples

### Step 3 — Multi-TF Context (if daily)
```bash
python scripts/screener.py --stocks <TICKER> --tf 1w
```
State whether weekly aligns with daily (higher conviction) or conflicts.

### Step 4 — Actionable Summary
- If BUY: "Entry at X, SL at Y, targets Z1/Z2. Risk: ₹N per share."
- If SELL: "Breakdown below X. Avoid/exit if holding."
- If NEUTRAL: "No setup. Key level to watch: X (breakout above = BUY trigger)."

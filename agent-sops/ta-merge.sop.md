# SOP — TA Multi-Timeframe Merge

**Triggered when**: "MTF scan", "multi-timeframe <INDEX>", "daily+weekly alignment"

## Input
- Index name (default: NIFTY_UNIVERSE)

## Steps

### Step 1 — Run MTF Analysis
```bash
cd ~/Documents/stock-guru/runtime/technical-analysis-screener
source .venv/bin/activate
python scripts/mtf.py --index <INDEX>
```

### Step 2 — Interpret Results
MTF alignment categories:
- **ALIGNED_BULL**: Daily BUY + Weekly BUY = highest conviction long
- **ALIGNED_BEAR**: Daily SELL + Weekly SELL = highest conviction short/avoid
- **DAILY_ONLY_BULL**: Daily BUY + Weekly neutral = momentum trade, tighter SL
- **CONFLICT**: Daily vs Weekly disagree = WAIT

### Step 3 — Output
```
═══ MTF ANALYSIS — <INDEX> — <DATE> ═══

🟢 ALIGNED BULL (daily + weekly BUY):
  <STOCK> — Daily: +X, Weekly: +Y, ADX: Z

🔴 ALIGNED BEAR (daily + weekly SELL):
  <STOCK> — Daily: -X, Weekly: -Y

⚡ DAILY ONLY (entry possible, tighter risk):
  <STOCK> — Daily: +X, Weekly: neutral
```

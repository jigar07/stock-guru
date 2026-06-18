# SOP — Options Chain Analysis

**Triggered when**: "option chain", "PCR", "max pain", "OI analysis"

## Input
- Symbol (NIFTY or BANKNIFTY)

## Steps

### Step 1 — Fetch Chain
```bash
cd ~/Documents/stock-guru/runtime/options-strategy-agent
source .venv/bin/activate
python scripts/agent.py --chain NIFTY
# Save for replay:
python scripts/agent.py --chain NIFTY --save-chain nifty_today.json
```

### Step 2 — Present Analysis
- PCR (Put-Call Ratio): > 1.2 = bullish support, < 0.7 = bearish
- Max Pain strike (where most options expire worthless)
- OI quadrants: which strikes have highest OI build-up
- Change in OI (vs previous day) — where is smart money positioning
- Immediate support/resistance from OI clusters

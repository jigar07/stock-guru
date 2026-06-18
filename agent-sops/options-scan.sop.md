# SOP — Options Regime Scan

**Triggered when**: "options scan", "what strategy for NIFTY", "options regime"

## Input
- Symbol (default: NIFTY)
- Optional: `--mock` for outside market hours

## Steps

### Step 1 — Run Scan
```bash
cd ~/Documents/stock-guru/runtime/options-strategy-agent
source .venv/bin/activate
python scripts/agent.py --scan NIFTY
# Outside market hours:
python scripts/agent.py --scan NIFTY --mock
```

### Step 2 — Present Results
- Regime classification (VIX level + trend assessment)
- Chain analysis summary (PCR, Max Pain, OI quadrants)
- 9 strategy verdicts ranked: ENTER_NOW / WAIT / AVOID
- Top recommendation with full position structure

### Step 3 — If ENTER_NOW found
Show full build output:
- All legs with strikes and premiums
- Net credit/debit
- Max profit / Max loss / Breakevens
- Greeks (Delta, Gamma, Theta, Vega)
- Margin requirement
- Adjustment triggers

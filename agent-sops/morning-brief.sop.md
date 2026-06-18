# SOP — Morning Brief

**Triggered when**: "morning brief", "what's happening today", daily routine (via morning.sh)

## Input
- None required (uses defaults: NIFTY50 daily + NIFTYNXT50 daily + options regime)

## Output
- TA scan results (BUY/SELL/ZONE for today)
- CANSLIM 52W high candidates (if any)
- Options regime assessment (VIX + recommended strategy type)
- Paper trade position check (open positions status)

## Steps

### Step 1 — TA Daily Scan
```bash
cd ~/Documents/stock-guru/runtime/technical-analysis-screener
source .venv/bin/activate
python scripts/screener.py --index NIFTY50 --tf 1d
python scripts/screener.py --index NIFTYNXT50 --tf 1d
```
Capture: top BUY candidates, any SELL warnings on held positions.

### Step 2 — CANSLIM 52W High Check
```bash
cd ~/Documents/stock-guru/runtime/canslim-screener
source .venv/bin/activate
python find_52w_high.py NIFTY50 NIFTYNXT50
```
If any found at 52W high → note for potential CANSLIM scoring later.

### Step 3 — Options Regime Check
```bash
cd ~/Documents/stock-guru/runtime/options-strategy-agent
source .venv/bin/activate
python scripts/agent.py --scan NIFTY --mock
```
Capture: VIX level, regime classification, top strategy recommendation.

### Step 4 — Paper Trade Position Review
Check Google Sheets (tab '2026') for open positions.
For each open position: compare current price vs SL / T1 / T2 levels.
Flag any positions where SL is at risk or T1 has been hit.

### Step 5 — Compose Brief
Present as a structured morning summary:
```
═══ MORNING BRIEF — <DATE> ═══

📊 MARKET REGIME: [Bull/Range/Bear] | VIX: X.X | NIFTY: XXXXX

📈 TA SIGNALS (Daily):
  BUY: <top 3 with score>
  SELL: <any warnings>

🏆 52W HIGHS: <count> stocks at new highs today

📋 OPEN POSITIONS: <count> active
  <position status vs SL/targets>

🎯 TODAY'S ACTION:
  <1-2 specific actionable items or "no action needed">
```

## Timing
- Run after 15:30 IST (daily bars sealed)
- Total duration: ~3-5 minutes

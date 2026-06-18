# SOP — CANSLIM 52-Week High Chain

**Triggered when**: "52-week highs in <INDEX>", "breakouts in NIFTY", "CANSLIM-worthy at 52W high"

## Input
- Index name(s)

## Steps

### Step 1 — Find 52W Highs
```bash
cd ~/Documents/stock-guru/runtime/canslim-screener
source .venv/bin/activate
python find_52w_high.py NIFTY50 NIFTYNXT50
# Or broader:
python find_52w_high.py NIFTY500 --threshold 0.95
```

### Step 2 — Chain with CANSLIM (if candidates found)
```bash
python canslim_52w_highs.py NIFTY500 --min-composite 70
```
This runs CANSLIM on all stocks at 52W high and filters to Strong+.

### Step 3 — Present Results
```
═══ 52W HIGH + CANSLIM — <INDEX> — <DATE> ═══

Stocks at 52W high: N
CANSLIM-qualified (>= 70): M

Symbol | % from 52W High | Composite | Rating
XXX    | 0.5%            | 82.3      | Exceptional
...
```

### Step 4 — Offer TA Follow-up
"Want me to check entry timing via TA for the top candidates?"

## N-Week Variant (26W)
```bash
python find_high.py NIFTY500 --weeks 26
python canslim_high.py NIFTY500 --weeks 26 --min-composite 65
```

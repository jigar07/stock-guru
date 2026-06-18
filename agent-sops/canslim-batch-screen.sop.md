# SOP — CANSLIM Batch/Universe Screen

**Triggered when**: "screen NIFTY50", "run CANSLIM on SP500", "score these stocks: X Y Z"

## Input
- Universe name OR list of tickers

## Steps

### Step 1 — Run Screen
```bash
cd ~/Documents/stock-guru/runtime/canslim-screener
source .venv/bin/activate

# Universe
python screener.py --universe india_nifty50
python screener.py --universe india_nifty500
python screener.py --universe us_sp500

# Specific tickers
python screener.py AAPL MSFT NVDA GOOGL META
```

### Step 2 — Present Ranked Results
Sort by composite score descending. Show:
```
═══ CANSLIM SCREEN — <UNIVERSE> — <DATE> ═══
Scanned: N | Strong+: X | Above Avg: Y | Avoid: Z

TOP PICKS (Composite >= 70):
Rank | Symbol | Composite | Raw | Rating | Verdict
1    | XXX    | 85.2      | 12  | Exceptional | Buy
...

WATCH (60-69):
...
```

### Step 3 — Offer Follow-ups
- "Want detailed analysis on any of the top picks?"
- "Want me to cross-check with TA for entry timing?"
- "Want 52W high candidates from this universe?"

## Available Universes
India: `india_nifty50`, `india_nifty500`, `india_midcap150`, `india_smallcap250`
US: `us_sp500`, `us_sp600_smallcap`, `us_russell2000`
Sector: `india_nifty_pharma`, `india_nifty_infra`, `india_nifty_healthcare`

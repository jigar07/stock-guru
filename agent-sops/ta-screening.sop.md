# SOP — TA Index Screening

**Triggered when**: "screen <INDEX>", "ta scan <INDEX>", "daily breakouts in <INDEX>"

## Input
- Index name (NIFTY50, NIFTYNXT50, NIFTY_UNIVERSE, etc.)
- Timeframe (default: 1d). Options: 5m, 15m, 75m, 1h, 1d, 1w, 1mo

## Output
- Ranked table: BUY zone / SELL zone / WATCHLIST
- CSV appended to `output/YYYY_MM_<INDEX>_<tf>.csv`

## Steps

### Step 1 — Setup
```bash
cd ~/Documents/stock-guru/runtime/technical-analysis-screener
source .venv/bin/activate
```

### Step 2 — Run Screener
```bash
python scripts/screener.py --index <INDEX> --tf <TIMEFRAME>
```

### Step 3 — Present Results
Show the standard format:
```
═══ <INDEX> — <TIMEFRAME> — <DATE> ═══
Scanned: N stocks · BUY: x · SELL: y · WATCH: z · NEUTRAL: w

═══ BUY ZONE ═══
Symbol | Score | Confluences | Entry | SL | T1 | T2
...
```

### Step 4 — Highlight Key Findings
- Top 3 BUY candidates with brief reasoning
- Any SELL warnings on commonly held stocks
- Notable pattern formations approaching trigger

## Common Variations
- `--index NIFTY50 --tf 1w` for weekly swing scan
- `--index NIFTY_UNIVERSE --tf 1d` for broad daily scan (100+ stocks, ~60s)
- Add `--verbose` for detailed per-stock confluence log

# SOP — Weekly Scan

**Triggered when**: "weekly scan", "weekend analysis", weekly routine (via weekly.sh), Friday/Saturday

## Input
- None required (uses full universe: NIFTY_UNIVERSE weekly + CANSLIM broad screen)

## Output
- Weekly TA MTF analysis (daily + weekly alignment)
- CANSLIM universe screen with top picks
- Guru screener cross-check on top CANSLIM picks
- Watchlist update

## Steps

### Step 1 — TA Weekly + MTF Analysis
```bash
cd ~/Documents/stock-guru/runtime/technical-analysis-screener
source .venv/bin/activate
python scripts/screener.py --index NIFTY_UNIVERSE --tf 1w
python scripts/mtf.py --index NIFTY_UNIVERSE
```
Capture: stocks where daily AND weekly align (high conviction signals).

### Step 2 — CANSLIM Full Universe Screen
```bash
cd ~/Documents/stock-guru/runtime/canslim-screener
source .venv/bin/activate
python screener.py --universe india_nifty500
python canslim_52w_highs.py NIFTY500 --min-composite 70
```
Capture: top 10 by composite score + 52W high candidates scoring Strong+.

### Step 3 — Guru Cross-Check (top CANSLIM picks)
```bash
cd ~/Documents/stock-guru/runtime/guru-screener
PYTHON=../canslim-screener/.venv/bin/python
$PYTHON screen.py NIFTY500 --strategy lynch-garp
$PYTHON screen.py NIFTY500 --strategy piotroski-fscore
```
Capture: which CANSLIM top picks also pass Lynch GARP or Piotroski >= 7.

### Step 4 — Confluence Identification
Cross-reference:
- TA weekly BUY + CANSLIM Strong (>=70) + Guru PASS = **highest conviction**
- TA weekly BUY + CANSLIM Moderate (60-69) = **watch for entry**
- CANSLIM Strong + TA NEUTRAL = **fundamentals strong, wait for technical setup**

### Step 5 — Watchlist Update
Update watchlist with:
- New additions (from confluence)
- Removals (thesis broken or SL hit)
- Position sizing pre-calc for top 3 candidates

### Step 6 — Weekly Report
Save to `~/Documents/stock-guru/runtime/weekly_reports/<date>/`:
- `SUMMARY.md` — executive summary
- `ta_weekly_*.md` — full TA results
- `canslim_*.md` — full CANSLIM results

## Timing
- Run Friday EOD or Saturday morning
- Total duration: ~15-25 minutes (large universe)

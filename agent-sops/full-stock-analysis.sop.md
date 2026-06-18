# SOP — Full Stock Analysis

**Triggered when**: "full analysis on <stock>", "everything on <stock>", "deep dive <stock>"

## Input
- Stock name or ticker (e.g., "RELIANCE", "Dr Reddy", "NVDA")

## Output
- Complete multi-agent assessment from all 4 perspectives
- Unified verdict with confidence level
- Trade plan (if actionable)

## Steps

### Step 1 — Resolve Ticker
Identify the correct ticker with exchange suffix.
- Indian: append `.NS` if bare name
- US: use as-is
- Ambiguous: ask user for clarification

### Step 2 — CANSLIM Analysis
```bash
cd ~/Documents/stock-guru/runtime/canslim-screener
source .venv/bin/activate
python screener.py <TICKER>
```
Capture: composite score /100, per-letter breakdown, verdict, red flags.

### Step 3 — TA Analysis (Daily + Weekly)
```bash
cd ~/Documents/stock-guru/runtime/technical-analysis-screener
source .venv/bin/activate
python scripts/screener.py --stocks <TICKER> --tf 1d
python scripts/screener.py --stocks <TICKER> --tf 1w
```
Capture: daily verdict + weekly verdict + confluence count + key levels.

### Step 4 — Guru Screener (all strategies)
```bash
cd ~/Documents/stock-guru/runtime/guru-screener
PYTHON=../canslim-screener/.venv/bin/python
$PYTHON screen.py NIFTY50 --strategy graham-defensive --limit 1  # filter just this stock
$PYTHON screen.py NIFTY50 --strategy buffett-quality --limit 1
$PYTHON screen.py NIFTY50 --strategy lynch-garp --limit 1
$PYTHON screen.py NIFTY50 --strategy piotroski-fscore --limit 1
```
Note: Run with the stock's universe. Capture: which gurus would buy this stock.

### Step 5 — Synthesize Unified Verdict
```
═══ FULL ANALYSIS — <STOCK> — <DATE> ═══

📊 CANSLIM: <score>/100 (<rating>) — <verdict>
📈 TA Daily: <verdict> (score <X>) | Weekly: <verdict> (score <Y>)
🎓 GURU: Graham [P/F] | Buffett [P/F] | Lynch [P/F] | Piotroski [X/9]

═══ UNIFIED VERDICT ═══
<BUY / WATCH / AVOID / DO NOT BUY>
Confidence: <HIGH / MEDIUM / LOW>
Reasoning: <1-2 sentences>

═══ TRADE PLAN (if BUY) ═══
Entry: ₹XXXX | SL: ₹XXXX | T1: ₹XXXX | T2: ₹XXXX
Position size: X shares (2% risk = ₹XXXX)
```

### Step 6 — Confidence Rules
- **HIGH**: CANSLIM >= 70 + TA BUY (daily+weekly aligned) + >= 2 Guru PASS
- **MEDIUM**: CANSLIM >= 60 + TA BUY (at least daily) + >= 1 Guru PASS
- **LOW**: Mixed signals across agents
- **AVOID**: CANSLIM < 50 OR TA SELL OR M=0

## Timing
- ~2-3 minutes per stock (all 4 agents)

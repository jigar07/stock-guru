# SOP — Guru Compare Investors

**Triggered when**: "compare Graham vs Buffett", "which strategy is best for <universe>", "investor comparison"

## Input
- 2+ investor strategies to compare
- Universe to test on

## Steps

### Step 1 — Run Each Strategy
```bash
cd ~/Documents/stock-guru/runtime/guru-screener
PYTHON=../canslim-screener/.venv/bin/python

$PYTHON screen.py <UNIVERSE> --strategy <strategy1>
$PYTHON screen.py <UNIVERSE> --strategy <strategy2>
```

### Step 2 — Compare Results

| Dimension | Strategy A | Strategy B |
|---|---|---|
| Philosophy | Value/Safety | Growth/Quality |
| Pass rate | X/N (Y%) | A/N (B%) |
| Overlap | Z stocks in both |
| Unique picks | ... | ... |
| Best for | Defensive/recession | Bull market |

### Step 3 — Explain Differences
- Why does stock X pass Graham but fail Buffett?
- What kind of market rewards each strategy?
- Which aligns better with current regime (VIX/trend)?

### Step 4 — Recommendation
Based on current market conditions, recommend which strategy to weight heavier.

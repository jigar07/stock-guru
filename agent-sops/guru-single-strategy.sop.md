# SOP — Guru Single Strategy Screen

**Triggered when**: "Graham defensive on NIFTY500", "run Buffett quality", "Piotroski F-Score on MIDCAP150"

## Input
- Strategy name (graham-defensive, buffett-quality, lynch-garp, cornerstone-growth, cornerstone-value, magic-formula, piotroski-fscore, value-composite)
- Universe (default: NIFTY500)
- Optional: --top N (for rank strategies)

## Steps

### Step 1 — Run Screen
```bash
cd ~/Documents/stock-guru/runtime/guru-screener
PYTHON=../canslim-screener/.venv/bin/python

# Filter strategies (PASS/WATCH/FAIL)
$PYTHON screen.py <UNIVERSE> --strategy graham-defensive
$PYTHON screen.py <UNIVERSE> --strategy buffett-quality
$PYTHON screen.py <UNIVERSE> --strategy lynch-garp
$PYTHON screen.py <UNIVERSE> --strategy piotroski-fscore

# Rank strategies (top-N portfolio)
$PYTHON screen.py <UNIVERSE> --strategy cornerstone-growth --top 25
$PYTHON screen.py <UNIVERSE> --strategy cornerstone-value --top 25
$PYTHON screen.py <UNIVERSE> --strategy magic-formula --top 25
$PYTHON screen.py <UNIVERSE> --strategy value-composite --top 25
```

### Step 2 — Present Results

**For filter strategies:**
```
═══ <INVESTOR> — <UNIVERSE> — <DATE> ═══
Scanned: N · PASS: X · WATCH: Y · FAIL: Z

PASS:
  SYMBOL — metric1: value (✓), metric2: value (✓), ...
  ...

WATCH (borderline):
  SYMBOL — reason for borderline
```

**For rank strategies:**
```
═══ <INVESTOR> Top 25 — <UNIVERSE> — <DATE> ═══

Rank | Symbol | Key Metric 1 | Key Metric 2 | Combined Score
1    | XXX    | 42%          | 8.2%         | 95th pctl
...
```

### Step 3 — Context
Always state:
- What this strategy tests for (1-sentence philosophy)
- Known limitations of the implementation
- Suggested universe if current one is too narrow

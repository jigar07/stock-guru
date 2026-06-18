# SOP — Guru Multi-Strategy Screen

**Triggered when**: "run all strategies on <UNIVERSE>", "which investors would buy <stock>", "multi-guru scan"

## Input
- Universe or stock ticker
- Optional: subset of strategies

## Steps

### Step 1 — Run All 8 Strategies
```bash
cd ~/Documents/stock-guru/runtime/guru-screener
PYTHON=../canslim-screener/.venv/bin/python

$PYTHON screen.py <UNIVERSE> --strategy graham-defensive
$PYTHON screen.py <UNIVERSE> --strategy buffett-quality
$PYTHON screen.py <UNIVERSE> --strategy lynch-garp
$PYTHON screen.py <UNIVERSE> --strategy piotroski-fscore
$PYTHON screen.py <UNIVERSE> --strategy cornerstone-growth --top 25
$PYTHON screen.py <UNIVERSE> --strategy cornerstone-value --top 25
$PYTHON screen.py <UNIVERSE> --strategy magic-formula --top 25
$PYTHON screen.py <UNIVERSE> --strategy value-composite --top 25
```

### Step 2 — Cross-Reference
Find stocks that appear in multiple strategy results:
- Appears in 4+ strategies → "Multi-guru consensus" (highest conviction)
- Appears in 2-3 → "Partial consensus"
- Appears in 1 only → "Style-specific pick"

### Step 3 — Present Consensus Table
```
═══ MULTI-GURU CONSENSUS — <UNIVERSE> — <DATE> ═══

Symbol | Graham | Buffett | Lynch | Piotroski | Cornerstone-G | Cornerstone-V | Magic | VC2 | Count
XXX    | PASS   | PASS    | PASS  | 8/9       | Top-10        | —             | Top-5 | —   | 5/8
YYY    | WATCH  | PASS    | PASS  | 7/9       | —             | Top-15        | —     | —   | 3/8
```

## Single Stock Variant
"Which investors would buy RELIANCE?"
→ Run each strategy on just that stock → report PASS/FAIL per investor.

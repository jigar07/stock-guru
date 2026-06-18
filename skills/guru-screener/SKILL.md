name: guru-screener
description: |
  Fundamental screener encoding legendary investor strategies.
  Trigger on: "Graham defensive on NIFTY500", "what would Buffett buy",
  "Lynch GARP screen", "Piotroski F-Score MIDCAP150", "magic formula top 25",
  "cornerstone growth", "value composite", "run <investor> on <universe>",
  "compare strategies on <universe>".
  8 presets. Outputs PASS/WATCH/FAIL or top-N ranked portfolios.

# Guru Screener

## Location

```
~/Documents/stock-guru/runtime/guru-screener/
```

## Setup

```bash
cd ~/Documents/stock-guru/runtime/guru-screener
# Uses canslim-screener's venv (shared dependencies)
PYTHON=../canslim-screener/.venv/bin/python
```

## Entry Points

### Run a Specific Investor Strategy
```bash
$PYTHON screen.py NIFTY500 --strategy graham-defensive
$PYTHON screen.py NIFTY500 --strategy buffett-quality
$PYTHON screen.py NIFTY500 --strategy lynch-garp
$PYTHON screen.py NIFTY500 --strategy cornerstone-growth --top 25
$PYTHON screen.py NIFTY500 --strategy cornerstone-value --top 25
$PYTHON screen.py NIFTY500 --strategy magic-formula --top 25
$PYTHON screen.py NIFTY500 --strategy piotroski-fscore
$PYTHON screen.py NIFTY500 --strategy value-composite --top 25
```

### Quick Test (small universe)
```bash
$PYTHON screen.py NIFTY50 --strategy lynch-garp --limit 5 --no-write
```

### Different Universe
```bash
$PYTHON screen.py MIDCAP150 --strategy piotroski-fscore
$PYTHON screen.py SP500 --strategy magic-formula --top 30
```

## Available Presets (8)

| Preset | Investor | Kind | What it does |
|---|---|---|---|
| `graham-defensive` | Benjamin Graham | filter | Earnings stability, low P/E, low debt |
| `buffett-quality` | Warren Buffett | filter | Consistent ROE, moats, quality |
| `lynch-garp` | Peter Lynch | filter | Growth-at-reasonable-price (PEG focus) |
| `cornerstone-growth` | O'Shaughnessy | rank | Earnings growth + momentum |
| `cornerstone-value` | O'Shaughnessy | rank | Market leaders by dividend yield |
| `magic-formula` | Joel Greenblatt | rank | ROIC + earnings yield |
| `piotroski-fscore` | Joseph Piotroski | filter | 9-point balance sheet health |
| `value-composite` | O'Shaughnessy | rank | Multi-factor cheapness (decile) |

### Filter vs Rank

- **Filter** presets: each stock gets PASS / WATCH / FAIL verdict
- **Rank** presets: stocks are scored and ranked, use `--top N` for portfolio

## Output

- Terminal: formatted results table
- File: `reports/<date>_<universe>_<strategy>.md`
- Suppress file: `--no-write`

## Universe Matters

Value/GARP/Graham screens on narrow indices (NIFTY50) often return 0-1 passers.
Use **NIFTY500 / MIDCAP150 / SP500** for meaningful candidate lists.

## Reference Docs

Strategy rules, thresholds, and rationale: `~/Documents/stock-guru/runtime/reference/`
- `benjamin-graham.md`, `warren-buffett.md`, `peter-lynch.md`
- `james-oshaughnessy.md`, `joel-greenblatt.md`, `joseph-piotroski.md`

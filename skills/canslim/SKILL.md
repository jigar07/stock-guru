name: canslim
description: |
  CANSLIM stock screener (William O'Neil methodology). Trigger on:
  "analyze <ticker>", "CANSLIM <stock>", "score <ticker>",
  "52-week high in <index>", "screen <index>", "find breakouts in <index>",
  or any buy/watch/avoid verdict request. Supports bare names (DRREDDY,
  "Dr Reddy") via auto-resolver. Multi-market: US, India, Japan, Europe, HK.
  Outputs raw score /14 AND weighted composite /100 + 7-band rating.

# CANSLIM Screener

## Location

```
~/Documents/stock-guru/runtime/canslim-screener/
```

## Setup

```bash
cd ~/Documents/stock-guru/runtime/canslim-screener
source .venv/bin/activate
```

## Entry Points

### Single/Batch CANSLIM
```bash
python screener.py NVDA                         # single, detailed
python screener.py AAPL MSFT GOOGL              # batch, ranked
python screener.py --universe india_nifty50     # whole universe
python screener.py DRREDDY                      # bare name → auto-resolves
python screener.py "Dr Reddy"                   # company name works too
```

### 52-Week High Scan
```bash
python find_52w_high.py NIFTY50                 # within 2% of 52W high
python find_52w_high.py SP500 --threshold 0.95  # within 5%
```

### Chained — 52W High + CANSLIM (most valuable)
```bash
python canslim_52w_highs.py NIFTY50
python canslim_52w_highs.py SP500 --rescan --min-composite 70
```

### N-Week Highs (26W, custom)
```bash
python find_high.py NIFTY500 --weeks 26
python canslim_high.py NIFTY500 --weeks 26 --min-composite 65
```

### Backtest
```bash
python -m backtest.path_a_momentum              # price-only momentum
python -m backtest.path_b_walkforward           # live walk-forward tracking
```

## Scoring

| Letter | Measures | Weight |
|---|---|---|
| C | Quarterly EPS & Revenue YoY | 15% |
| A | Annual EPS CAGR + ROE + CF | 20% |
| N | Price near 52W high + breakout | 15% |
| S | Float, D/E, volume accumulation | 15% |
| L | Relative Strength vs benchmark | 20% |
| I | Institutional ownership (20-70% sweet spot) | 10% |
| M | Market direction (dealbreaker if 0) | 5% |

Raw: /14 (0-2 per letter). Weighted composite: /100. 7-band rating.

## Verdict Bands

| Composite | Rating | Action |
|---|---|---|
| 90-100 | Exceptional+ | Strong Buy |
| 80-89 | Exceptional | Buy |
| 70-79 | Strong | Buy/Watch |
| 60-69 | Above Average | Watch |
| 50-59 | Average | Avoid |
| 40-49 | Below Average | Avoid |
| <40 | Weak | Avoid |

**M=0 override**: Market downtrend → "Do Not Buy" regardless of score.

## Universes

Preset ticker lists in `universes/`:
- India: `india_nifty50`, `india_nifty500`, `india_midcap150`, `india_smallcap250`, `india_microcap250`
- US: `us_sp500`, `us_sp600_smallcap`, `us_russell2000`
- Sector: `india_nifty_pharma`, `india_nifty_infra`, etc.

## Output

- Reports: `reports/canslim_screen_<date>.md` + `.json` + `.html`
- 52W High: `52weeksHigh/<date>_<index>.md`
- Chained: `52weeksHigh/<date>_<index>_canslim.md`

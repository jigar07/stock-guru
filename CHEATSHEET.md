# Stock Guru — Cheatsheet

One-liner reference for every capability. All paths from `~/Documents/stock-guru/runtime/`.

---

## Unified Briefs

| Command | What |
|---|---|
| `./morning.sh` | Daily: TA daily + CANSLIM 52W + options regime → `daily_briefs/<DATE>/` (~90s) |
| `./morning.sh NIFTY50` | Daily brief, NIFTY50 only |
| `./weekly.sh` | Weekly: TA weekly+MTF + CANSLIM deep + options monthly → `weekly_briefs/<DATE>/` (~3min) |
| `./weekly.sh NIFTY50` | Weekly brief, NIFTY50 only |

---

## TA Screener (`technical-analysis-screener/`)

```bash
cd technical-analysis-screener && source .venv/bin/activate
```

| Command | What |
|---|---|
| `python scripts/screener.py --index NIFTY50 --tf 1d` | Daily scan |
| `python scripts/screener.py --index NIFTYNXT50 --tf 1w` | Weekly scan |
| `python scripts/screener.py --index NIFTY_UNIVERSE --tf 1d` | Broad scan (~150 stocks) |
| `python scripts/screener.py --stocks RELIANCE TATASTEEL --tf 1d` | Single/few stocks |
| `python scripts/mtf.py --index NIFTY50` | Multi-timeframe merge (daily+weekly) |
| `python scripts/backtest.py --index NIFTY50 --tf 1d --start 2025-06-01 --end 2026-01-01` | Backtest |
| `python scripts/backtest_analyze.py output/backtest_*.csv` | Analyze backtest results |

---

## CANSLIM Screener (`canslim-screener/`)

```bash
cd canslim-screener && source .venv/bin/activate
```

| Command | What |
|---|---|
| `python screener.py NVDA` | Single stock (US) |
| `python screener.py DRREDDY` | Single stock (India, auto-resolves) |
| `python screener.py AAPL MSFT GOOGL` | Batch, ranked |
| `python screener.py --universe india_nifty50` | Full universe |
| `python screener.py --universe india_nifty500` | Broad universe |
| `python find_52w_high.py NIFTY50` | 52W high scan (within 2%) |
| `python find_52w_high.py SP500 --threshold 0.95` | 52W high (within 5%) |
| `python canslim_52w_highs.py NIFTY500` | Chained: 52W + CANSLIM |
| `python canslim_52w_highs.py NIFTY500 --min-composite 70` | Only Strong+ |
| `python canslim_52w_highs.py NIFTY50 --top-deep 5` | Full scorecards for top 5 |
| `python find_high.py NIFTY500 --weeks 26` | 26-week high scan |
| `python canslim_high.py NIFTY500 --weeks 26` | Chained: 26W + CANSLIM |
| `python -m backtest.path_a_momentum` | Momentum backtest |
| `python -m backtest.path_b_walkforward` | Walk-forward tracking |

---

## Options Strategy Agent (`options-strategy-agent/`)

```bash
cd options-strategy-agent && source .venv/bin/activate
```

| Command | What |
|---|---|
| `python scripts/agent.py --list-strategies` | Show all 9 strategies |
| `python scripts/agent.py --explain iron_fly_setup_1` | Explain a strategy |
| `python scripts/agent.py --build iron_fly_setup_1 --symbol NIFTY` | Build position |
| `python scripts/agent.py --build strangle_positional --symbol BANKNIFTY --save` | Build + save |
| `python scripts/agent.py --scan NIFTY` | Regime + all strategy verdicts |
| `python scripts/agent.py --scan NIFTY --mock` | Scan outside market hours |
| `python scripts/agent.py --chain NIFTY` | Chain analysis (PCR, max pain, OI) |
| `python scripts/agent.py --list-positions` | List open positions |
| `python scripts/agent.py --close-position <file> --realized-pnl 350` | Close position |
| `python scripts/agent.py --monitor --once` | One-time position check |
| `python scripts/agent.py --monitor --interval 30m` | Continuous + Telegram |
| `python scripts/agent.py --backtest iron_condor_monthly` | Backtest single |
| `python scripts/agent.py --backtest compare` | Compare all 5 |
| `python scripts/agent.py --backtest iron_condor_monthly --start 2024-01-01 --end 2024-12-31` | Custom range |

---

## Guru Screener (`guru-screener/`)

```bash
cd guru-screener && PYTHON=../canslim-screener/.venv/bin/python
```

| Command | What |
|---|---|
| `$PYTHON screen.py NIFTY500 --strategy graham-defensive` | Graham defensive filter |
| `$PYTHON screen.py NIFTY500 --strategy buffett-quality` | Buffett quality filter |
| `$PYTHON screen.py NIFTY500 --strategy lynch-garp` | Lynch GARP filter |
| `$PYTHON screen.py NIFTY500 --strategy piotroski-fscore` | Piotroski 9-point |
| `$PYTHON screen.py NIFTY500 --strategy cornerstone-growth --top 25` | O'Shaughnessy growth rank |
| `$PYTHON screen.py NIFTY500 --strategy cornerstone-value --top 25` | O'Shaughnessy value rank |
| `$PYTHON screen.py NIFTY500 --strategy magic-formula --top 25` | Greenblatt rank |
| `$PYTHON screen.py NIFTY500 --strategy value-composite --top 25` | Multi-factor cheapness |
| `$PYTHON screen.py NIFTY50 --strategy lynch-garp --limit 5 --no-write` | Quick test |
| `$PYTHON screen.py MIDCAP150 --strategy piotroski-fscore` | Different universe |
| `$PYTHON screen.py SP500 --strategy magic-formula --top 30` | US universe |

---

## Position Sizing (`scripts/sizing.py`)

```bash
python scripts/sizing.py --entry 3153 --sl 2860 --risk-pct 2 --portfolio 500000
```

---

## Key Directories

| Path | Contents |
|---|---|
| `technical-analysis-screener/output/` | TA signals, backtests |
| `canslim-screener/reports/` | CANSLIM scorecards |
| `canslim-screener/52weeksHigh/` | 52W high lists |
| `guru-screener/reports/` | Guru strategy results |
| `options-strategy-agent/output/` | Options scans |
| `options-strategy-agent/data/positions/` | Open position YAMLs |
| `options-strategy-agent/backtest/results/` | Backtest metrics + trades |
| `daily_briefs/` | Morning brief output |
| `weekly_briefs/` | Weekly brief output |
| `weekly_reports/` | Deep weekly analysis |
| `reference/` | Investor strategy source docs |
| `context/` | Course theory (TA + Options) |

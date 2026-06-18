name: options-strategy
description: |
  Options strategy recommender + position builder for NIFTY/BANKNIFTY.
  Signal-only (no execution). Trigger on: "options strategy", "iron fly",
  "strangle", "iron condor", "butterfly", "calendar", "build position",
  "option greeks", "what strategy for NIFTY", "adjust my position",
  "monitor options", "option chain analysis", "backtest iron condor".
  9 strategy setups. Backtest 5 strategies with adjustment simulation.

# Options Strategy Agent

## Location

```
~/Documents/stock-guru/runtime/options-strategy-agent/
```

## Setup

```bash
cd ~/Documents/stock-guru/runtime/options-strategy-agent
source .venv/bin/activate
```

## Entry Points

### List Strategies
```bash
python scripts/agent.py --list-strategies
```

### Explain a Strategy
```bash
python scripts/agent.py --explain iron_fly_setup_1
python scripts/agent.py --explain strangle_positional
```

### Build Position (compute Greeks, P&L, breakevens)
```bash
python scripts/agent.py --build iron_fly_setup_1 --symbol NIFTY
python scripts/agent.py --build strangle_positional --symbol BANKNIFTY --spot 52500 --iv 0.18
python scripts/agent.py --build iron_fly_adj8_with_strangle --symbol NIFTY --save
```

### Scan (regime + all-strategy recommendation)
```bash
python scripts/agent.py --scan NIFTY
python scripts/agent.py --scan NIFTY --mock          # synthesized chain
```

### Chain Analysis (PCR, Max Pain, OI quadrants)
```bash
python scripts/agent.py --chain NIFTY
python scripts/agent.py --chain NIFTY --save-chain nifty.json
```

### Monitor Open Positions
```bash
python scripts/agent.py --monitor --once
python scripts/agent.py --monitor --interval 30m  # with Telegram push
```

### Backtest (5 strategies + compare)
```bash
python scripts/agent.py --backtest iron_condor_monthly
python scripts/agent.py --backtest strangle_positional
python scripts/agent.py --backtest iron_fly_adj4_reverse_buying
python scripts/agent.py --backtest iron_fly_adj8_with_strangle
python scripts/agent.py --backtest iron_condor_monthly_managed
python scripts/agent.py --backtest compare                    # all 5 side-by-side
python scripts/agent.py --backtest iron_condor_monthly --start 2024-01-01 --end 2024-12-31
```

## Strategies (9 setups)

| Key | Name | Passive? |
|---|---|---|
| iron_fly_setup_1 | Iron Fly Standard Weekly | |
| iron_fly_setup_2 | Iron Fly Broken Wing | |
| iron_fly_setup_3 | Iron Fly Double | |
| iron_fly_adj4_reverse_buying | Iron Fly + Reverse Buying | ✅ |
| iron_fly_adj8_with_strangle | Iron Fly + Strangle Overlay | ✅ |
| strangle_positional | Strangle Positional | ✅ |
| iron_condor_monthly | Iron Condor Monthly | ✅ |
| calendar_monthly_diagonal | Calendar Monthly Diagonal | |
| butterfly_directional | Butterfly Directional 1:2:1 | |

## Persona

Default: `job-holder` — alerts for 4 passive strategies only.
Capital: ₹8L, 20% max per strategy.

## Output

- Scan CSV: `output/YYYY_MM_DD_SYMBOL_scan.csv`
- Alerts: `data/alerts.log` + `output/alerts/<timestamp>.md`
- Backtest: `backtest/results/*.csv` + `*.txt`

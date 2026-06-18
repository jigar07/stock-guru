# SOP — Options Strategy Backtest

**Triggered when**: "backtest iron condor", "does this strategy work", "historical options performance"

## Input
- Strategy key (or "compare" for all 5)
- Optional: --start, --end date range

## Steps

### Step 1 — Run Backtest
```bash
cd ~/Documents/stock-guru/runtime/options-strategy-agent
source .venv/bin/activate

# Single strategy
python scripts/agent.py --backtest iron_condor_monthly
python scripts/agent.py --backtest strangle_positional
python scripts/agent.py --backtest iron_fly_adj4_reverse_buying
python scripts/agent.py --backtest iron_fly_adj8_with_strangle
python scripts/agent.py --backtest iron_condor_monthly_managed

# Compare all 5
python scripts/agent.py --backtest compare

# Custom date range
python scripts/agent.py --backtest iron_condor_monthly --start 2024-01-01 --end 2024-12-31

# Save results
python scripts/agent.py --backtest strangle_positional --save
```

### Step 2 — Present Results
Key metrics per strategy:
- CAGR, Sharpe Ratio, Win Rate, Profit Factor
- Max Drawdown (peak-to-trough)
- Average trade duration
- Exit breakdown (profit target / stop loss / expiry / adjustment)
- Adjustment hit rate (for adj strategies)

### Step 3 — Compare Table (if compare mode)
```
Strategy                    | CAGR  | Sharpe | Win% | MaxDD | PF
iron_condor_monthly         | X%    | X.XX   | X%   | -X%   | X.X
strangle_positional         | X%    | X.XX   | X%   | -X%   | X.X
iron_fly_adj4_reverse       | X%    | X.XX   | X%   | -X%   | X.X
iron_fly_adj8_strangle      | X%    | X.XX   | X%   | -X%   | X.X
iron_condor_monthly_managed | X%    | X.XX   | X%   | -X%   | X.X
```

### Output Files
- Metrics: `backtest/results/<strategy>_metrics_<timestamp>.txt`
- Trades: `backtest/results/<strategy>_trades_<timestamp>.csv`
- Comparison: `backtest/results/comparison_<timestamp>.csv`

# SOP — Options Position Management

**Triggered when**: "list positions", "close position", "adjust position"

## Steps

### List Positions
```bash
cd ~/Documents/stock-guru/runtime/options-strategy-agent
source .venv/bin/activate
python scripts/agent.py --list-positions
```

### Close Position
```bash
python scripts/agent.py --close-position <filename.yaml> --realized-pnl <amount>
```

### Adjustment Decision
When breakeven is breached or 50% max-loss reached:
1. Check which adjustment the strategy supports (see strategy docs)
2. Build the adjustment leg
3. Update position YAML
4. Re-calculate net Greeks post-adjustment

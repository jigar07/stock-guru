# SOP — Options Position Monitoring

**Triggered when**: "monitor options", "check positions", "start monitoring"

## Steps

### One-time Check
```bash
cd ~/Documents/stock-guru/runtime/options-strategy-agent
source .venv/bin/activate
python scripts/agent.py --monitor --once
```

### Continuous Monitoring (with Telegram alerts)
```bash
set -a; source .env; set +a
python scripts/agent.py --monitor --interval 30m
```
- Respects market hours (09:15–15:30 IST, Mon–Fri)
- URGENT alerts → Telegram push
- WARN alerts → Telegram + terminal
- INFO → terminal only

### Alert Levels
| Level | Trigger | Action |
|---|---|---|
| URGENT | Breakeven breach, 75% max loss | Immediate adjustment/exit |
| WARN | 50% max loss, approaching breakeven | Review, prepare adjustment |
| INFO | Position update, theta decay report | No action needed |

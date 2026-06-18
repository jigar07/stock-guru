# Stock Guru — Architecture

## System Design

### Agent Hierarchy

```
stock-guru-orchestrator (master)
├── ta-screener           Technical signals (price action, indicators, patterns)
├── options-strategist    Options position building + Greeks + monitoring
├── canslim-screener      O'Neil CANSLIM fundamental scoring
└── guru-screener         Classic investor strategy filters
```

### Data Flow

```
Market Data (yfinance) ──→ Fetcher/DataClient ──→ Feature Extraction ──→ Scoring ──→ Verdict
                                                                                        │
                                                                          ┌─────────────┤
                                                                          ▼             ▼
                                                                    CSV/Report    Agent Response
```

### Code Location

All executable code lives in `~/Documents/stock-guru/runtime/`:

| Agent | Code Path | Entry Point |
|---|---|---|
| TA Screener | `technical-analysis-screener/scripts/` | `screener.py --index <IDX>` |
| Options | `options-strategy-agent/scripts/` | `agent.py --scan/--build/--backtest` |
| CANSLIM | `canslim-screener/` | `screener.py <tickers>` |
| Guru | `guru-screener/` | `screen.py <UNIVERSE> --strategy <name>` |

### Shared Infrastructure

- **Universes**: `canslim-screener/universes/*.txt` — shared by CANSLIM + Guru
- **Data Client**: `canslim-screener/data_client.py` — reused by Guru (`metrics.py` wraps it)
- **Context/Theory**: `stockmarket/context/` (TA + Options course material)
- **Reference Library**: `stockmarket/reference/` (investor strategy docs — source of truth for Guru presets)

### Multi-Agent Composition

The orchestrator can chain agents for deeper analysis:

1. **CANSLIM + TA Confluence**: CANSLIM finds fundamentally strong stocks → TA confirms entry timing
2. **52W High Chain**: Find stocks at 52W high → CANSLIM score them → TA check entry zone
3. **Guru + CANSLIM Cross-check**: Graham defensive filter → CANSLIM weighted score → rank
4. **Full Analysis**: Single stock through ALL agents → unified verdict

### Output Locations

| Agent | Output |
|---|---|
| TA Screener | `stockmarket/technical-analysis-screener/output/` |
| Options | `stockmarket/options-strategy-agent/output/` |
| CANSLIM | `stockmarket/canslim-screener/reports/` |
| Guru | `stockmarket/guru-screener/reports/` |
| Weekly Reports | `stockmarket/weekly_reports/` |

### Risk Management Rules (Cross-Agent)

- Max 5 open equity positions simultaneously
- 2% portfolio risk per trade (determines position size from SL distance)
- Options: ₹8L capital, 20% max per strategy (Kapil's rule)
- Never enter counter-trend trades (TA SELL + CANSLIM Buy = wait, don't force)
- M=0 (market downtrend) blocks ALL new longs regardless of individual stock score

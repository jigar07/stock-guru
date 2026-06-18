# Stock Guru — Multi-Agent Trading Intelligence

## Overview

Multi-agent system for Indian & US equity screening, technical analysis, options strategies, and fundamental scoring. Signal-only — no execution.

## Architecture

```
┌─────────────────────────────────────────────────────┐
│              stock-guru-orchestrator                 │
│         Routes intent → dispatches sub-agents       │
└────────┬──────────┬──────────┬──────────┬───────────┘
         │          │          │          │
    ┌────▼────┐ ┌───▼───┐ ┌───▼───┐ ┌────▼────┐
    │   TA    │ │Options│ │CANSLIM│ │  Guru   │
    │Screener │ │Strat  │ │Screen │ │Screener │
    └─────────┘ └───────┘ └───────┘ └─────────┘
```

- **Orchestrator** — parses user intent, dispatches to correct sub-agent, composes multi-agent flows (e.g., "CANSLIM + TA confluence")
- **TA Screener** — multi-timeframe technical analysis (EMA, RSI, ADX, patterns, SR, volume). BUY/SELL/ZONE verdicts with R-multiple plans
- **Options Strategist** — regime detection, 9 strategy setups, Greeks, position monitoring, backtesting. Signal-only
- **CANSLIM Screener** — William O'Neil methodology. 7-letter scoring (/14 raw, /100 weighted). Multi-market
- **Guru Screener** — Classic investor strategies (Graham, Buffett, Lynch, O'Shaughnessy, Greenblatt, Piotroski). PASS/FAIL or top-N ranked

## Build & Run

Python 3.12+ with uv/pip. All scripts live in `./runtime/` (the [stockmarket monorepo](https://github.com/jigar07/stockmarket) bundled here as a git submodule). After cloning, run `git submodule update --init --recursive` if you skipped `--recurse-submodules`.

```bash
# Daily brief (TA + CANSLIM + options scan)
cd ~/Documents/stock-guru/runtime && ./morning.sh

# Weekly deep scan
cd ~/Documents/stock-guru/runtime && ./weekly.sh

# Individual agents
cd ~/Documents/stock-guru/runtime/technical-analysis-screener && python scripts/screener.py --index NIFTY50
cd ~/Documents/stock-guru/runtime/canslim-screener && python screener.py --universe india_nifty50
cd ~/Documents/stock-guru/runtime/options-strategy-agent && python scripts/agent.py --scan NIFTY
cd ~/Documents/stock-guru/runtime/guru-screener && python screen.py NIFTY500 --strategy graham-defensive
```

## Structure

```
stock-guru/
├── AGENTS.md                    ← you are here (universal agent definition)
├── ARCHITECTURE.md              ← detailed system design
├── agents/                      ← agent-spec.json per sub-agent
├── agent-sops/                  ← step-by-step workflows (markdown)
├── context/                     ← domain knowledge (TA theory, options, risk rules)
├── skills/                      ← per-agent capability docs (triggers, inputs, outputs)
└── data/                        ← universe definitions, config references
```

Scripts & code live in `./runtime/` — the [stockmarket monorepo](https://github.com/jigar07/stockmarket) bundled as a git submodule. The top-level folder is the **brain** (agent definitions, knowledge, orchestration); `runtime/` is the **executable layer** (Python scripts, data fetchers, generated reports). Single `git clone --recurse-submodules` gets both.

## Key Conventions

- **Verdicts**: BUY / SELL / ZONE / WATCH / NEUTRAL (TA), Buy / Watch / Avoid (CANSLIM), PASS / FAIL (Guru), ENTER_NOW / WAIT / AVOID (Options)
- **Trade plans**: Entry, SL, T1 (2R), T2 (3R), trailing SL (1.6R after T1 hit)
- **Position sizing**: 2% risk per trade, max 5 open equity positions
- **Options capital**: ₹8L, 20% max per strategy allocation
- **Market hours**: Indian 09:15–15:30 IST. Wait for bar close before acting on daily signals
- **Data source**: yfinance (free, no key). Rate limit: ~2000 req/hr

## Gotchas

- yfinance rate-limits after heavy batch scans — add 1s sleep between symbols
- Indian tickers need `.NS` suffix (auto-resolved by CANSLIM, manual in TA screener's `indices.yaml`)
- Daily TF signals flip intraday — only trust sealed bars after 15:30 IST
- CANSLIM M-letter (Market Direction) is a dealbreaker — M=0 overrides everything to "Do Not Buy"
- Options VIX > 20 shifts strategy preference toward iron condor/strangle (wider wings)
- Guru screener on narrow indices (NIFTY50) often returns 0 passers — use NIFTY500/MIDCAP150

## Trigger Routing (Orchestrator Logic)

| User says... | Routes to |
|---|---|
| "screen NIFTY50", "analyze RELIANCE chart", "buy zone scan" | TA Screener |
| "iron fly", "build strangle", "options for NIFTY", "backtest iron condor" | Options Strategist |
| "CANSLIM NVDA", "score DRREDDY", "52-week highs in SP500" | CANSLIM Screener |
| "Graham defensive on NIFTY500", "what would Buffett buy", "Piotroski F-Score" | Guru Screener |
| "morning brief", "weekly scan", "full analysis on X" | Orchestrator (multi-agent) |

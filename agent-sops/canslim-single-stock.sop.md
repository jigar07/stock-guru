# SOP — CANSLIM Single Stock Analysis

**Triggered when**: "analyze <stock>", "CANSLIM <ticker>", "score <stock>"

## Input
- Stock name or ticker (bare name auto-resolves)

## Steps

### Step 1 — Run Screener
```bash
cd ~/Documents/stock-guru/runtime/canslim-screener
source .venv/bin/activate
python screener.py <TICKER>
```

### Step 2 — Present Full Output
Show the COMPLETE screener output (never truncate):
1. Header + quick-read verdict
2. ELI-12 explanation
3. About section
4. Management & Leadership
5. All 7 letter detail tables (C, A, N, S, L, I, M)
6. Forward Growth & Guidance
7. Red Flags & Risk Checklist
8. Final Scorecard (composite /100 + verdict)
9. Data Validation
10. Concall analysis prompt

### Step 3 — Concall Follow-up
Ask: "Want me to read the latest concall transcript?"
- If yes → fetch PDF, extract text, write deep-dive analysis
- If no → done

### Resolution Examples
- `DRREDDY` → `DRREDDY.NS` (auto)
- `"Dr Reddy"` → `DRREDDY.NS` (auto)
- `NVDA` → `NVDA` (US, no suffix)

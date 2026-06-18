# SOP — Paper Trade Entry

**Triggered when**: "enter trade", "paper trade <stock>", "add to paper portfolio", signal confirmation

## Input
- Stock ticker
- Entry price (or "at market" = current close)
- Source signal (which agent generated it)

## Output
- Complete trade record with all parameters
- Google Sheets update instruction

## Steps

### Step 1 — Validate Signal
Confirm the trade meets ALL entry conditions:
- [ ] TA verdict = BUY (score >= +3) on sealed daily bar
- [ ] Weekly trend aligned (not counter-trend)
- [ ] M-letter (market direction) not 0
- [ ] Open position count < 5
- [ ] No duplicate (not already holding this stock)

If ANY condition fails → REJECT with reason. Do not proceed.

### Step 2 — Calculate Trade Parameters
From TA screener output:
- **Entry**: signal price (or next day open if after hours)
- **SL**: as defined by TA trade plan (nearest S/R beyond 1 ATR)
- **Risk per share**: Entry − SL
- **Position size**: (Portfolio × 2%) ÷ Risk per share
- **T1**: Entry + 2 × Risk per share
- **T2**: Entry + 3 × Risk per share
- **Trail SL**: Entry + 1.6 × Risk per share (activate after T1)

### Step 3 — Record Trade
Format for Google Sheets (tab '2026'):
```
Date | Symbol | Entry | Qty | SL | T1 | T2 | Trail | Source | Status
```

### Step 4 — Set Monitoring Rules
- Check daily close vs SL (hard exit if breached)
- Check daily close vs T1 (book 50%, move SL to breakeven)
- Check daily close vs T2 (book remaining)
- Weekly: re-run TA to confirm thesis still valid

### Step 5 — Confirmation Output
```
═══ PAPER TRADE ENTERED ═══
<SYMBOL> | BUY @ ₹<entry> | Qty: <n> | Risk: ₹<amount> (2%)
SL: ₹<sl> (-<pct>%) | T1: ₹<t1> (+<pct>%) | T2: ₹<t2> (+<pct>%)
Source: <agent> | Date: <YYYY-MM-DD>
```

## Rules
- NEVER enter without a stop loss
- NEVER exceed 2% risk
- NEVER exceed 5 open positions
- If in doubt, WATCH don't ENTER

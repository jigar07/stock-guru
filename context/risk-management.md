# Risk Management Rules

## Equity Position Sizing

| Rule | Value | Rationale |
|---|---|---|
| Max risk per trade | 2% of portfolio | Survives 10 consecutive losers |
| Max open positions | 5 | Concentration for conviction |
| Position size | Risk amount ÷ (Entry − SL) | Derived from SL distance |
| Trailing SL | 1.6R after T1 hit | Lock partial profit |
| Breakeven SL | Move SL to entry after T1 | Eliminate downside |

## R-Multiple Framework

- **R** = distance from Entry to Stop Loss (risk unit)
- **T1** = 2R (first target — book 50%)
- **T2** = 3R (second target — book remaining)
- **Trail** = 1.6R (trailing stop after T1 hit)
- Minimum acceptable R:R = 2:1 (never enter worse)

## Options Capital Rules

| Rule | Value |
|---|---|
| Total options capital | ₹8,00,000 |
| Max per strategy | 20% (₹1,60,000) |
| Max concurrent strategies | 3 |
| Stop loss rule | 36% of credit received (iron fly) |
| Adjustment trigger | Breakeven breach or 50% max loss |

## Entry Conditions (must ALL be true)

### Equity
1. TA verdict = BUY (score >= +3) on sealed daily bar
2. Weekly trend aligned (not counter-trend)
3. M-letter (market direction) not 0
4. Position count < 5
5. Risk amount fits within 2% rule

### Options
1. VIX in acceptable range for strategy
2. DTE matches strategy profile (weekly: 4-7 DTE, monthly: 25-35 DTE)
3. Chain liquidity confirmed (bid-ask spread < 5% of premium)
4. Capital allocation within 20% rule
5. No major event in next 2 days (RBI, budget, elections)

## Exit Rules

### Equity
| Condition | Action |
|---|---|
| SL hit | Exit 100%, no questions |
| T1 hit | Book 50%, trail SL to 1.6R |
| T2 hit | Book remaining 50% |
| Thesis invalidated | Exit regardless of P&L |
| Max holding period (30 days) | Review — exit if stagnant |

### Options
| Condition | Action |
|---|---|
| Max loss exit (36% of credit) | Exit all legs |
| 50% profit | Consider early exit (theta captured) |
| Breakeven breach | Trigger adjustment workflow |
| 1 DTE | Exit regardless (gamma risk) |

## What NOT to Do

- Never average down a losing position
- Never remove a stop loss
- Never enter counter-trend (TA SELL + fundamentals look good = WAIT)
- Never size up after a winning streak (same 2% always)
- Never hold through known binary events without hedge
- Never enter at market open (wait 15 min for noise to settle)
- Never trust intraday daily-TF signals (wait for 15:30 close)

# Market Knowledge Base

## Indian Market (NSE/BSE)

- **Trading hours**: 09:15–15:30 IST (Mon–Fri)
- **Pre-open**: 09:00–09:08 IST (order collection), 09:08–09:12 (matching), 09:12–09:15 (buffer)
- **Expiry**: NIFTY weekly Thursday, BANKNIFTY weekly Wednesday, Monthly last Thursday
- **Lot sizes**: NIFTY = 75, BANKNIFTY = 30 (as of 2026)
- **Tick size**: ₹0.05 for options, ₹0.05 for equities
- **Circuit limits**: Index (10%, 15%, 20%), Stocks (5%, 10%, 20% based on band)
- **Settlement**: T+1 for equities, same-day for F&O

## Key Indian Indices

| Index | Constituents | Character |
|---|---|---|
| NIFTY 50 | 50 large-cap | Benchmark, highly liquid |
| NIFTY Next 50 | 51-100 by MCap | Growth-oriented large-cap |
| NIFTY MIDCAP 150 | 101-250 | Higher beta, momentum plays |
| NIFTY SMALLCAP 250 | 251-500 | High vol, illiquid tails |
| NIFTY 500 | Top 500 | Broadest screened universe |
| NIFTY BANK | ~12 banking stocks | High beta, options-heavy |

## US Market (NYSE/NASDAQ)

- **Trading hours**: 09:30–16:00 ET (Mon–Fri)
- **Pre-market**: 04:00–09:30 ET, **After-hours**: 16:00–20:00 ET
- **Key indices**: S&P 500, NASDAQ 100, Russell 2000

## India VIX Regime Bands

| VIX Range | Regime | Implication |
|---|---|---|
| < 12 | Ultra-low vol | Cheap hedges, narrow strategies work |
| 12–15 | Low normal | Standard iron fly/condor territory |
| 15–20 | Normal | Balanced — most strategies viable |
| 20–25 | Elevated | Widen wings, prefer iron condor/strangle |
| 25–35 | High | Trend likely, directional bias needed |
| > 35 | Crisis | Cash/hedge only, don't sell premium |

## Sector Classification (India)

| Sector | Key Stocks | Character |
|---|---|---|
| Banking/Finance | HDFCBANK, ICICIBANK, SBIN, KOTAKBANK | Rate-sensitive, NIM-driven |
| IT | TCS, INFY, WIPRO, HCLTECH | USD earners, defensive |
| Pharma | SUNPHARMA, DRREDDY, CIPLA | FDA-event-driven, export-heavy |
| Auto | TATAMOTORS, M&M, MARUTI | Cyclical, volume-sensitive |
| FMCG | HINDUNILVR, ITC, NESTLEIND | Defensive, margin-driven |
| Metals | TATASTEEL, HINDALCO, JSWSTEEL | Commodity cycle, China-linked |
| Energy | RELIANCE, ONGC, NTPC, ADANIGREEN | Mix of old/new energy |
| Infra | LARSEN, ADANIPORTS, ULTRACEMCO | Capex cycle, order-book |

## Data Source Notes

- **yfinance**: Free, no API key. ~2000 requests/hour limit.
- **Indian tickers**: Append `.NS` (NSE) or `.BO` (BSE). NSE preferred for liquidity.
- **Quarterly data**: yfinance provides 4-8 quarters (limited). FMP provides 20+ (paid).
- **Institutional data**: From yfinance `institutional_holders` — sometimes stale by 1 quarter.
- **Options chain**: NSE website / yfinance (delayed). Real-time needs broker API.

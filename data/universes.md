# Universe Reference

All universe files live in `~/Documents/stock-guru/runtime/canslim-screener/universes/`.
Shared by CANSLIM screener and Guru screener.

## Available Universes

### India
| Alias | File | Count | Description |
|---|---|---|---|
| NIFTY50 | `india_nifty50.txt` | 50 | Large-cap benchmark |
| NIFTY500 | `india_nifty500.txt` | 500 | Broadest screened universe |
| MIDCAP150 | `india_midcap150.txt` | 150 | Mid-cap (101-250 by MCap) |
| SMALLCAP250 | `india_smallcap250.txt` | 250 | Small-cap |
| SMALLCAP100 | `india_smallcap100.txt` | 100 | Top small-cap |
| MICROCAP250 | `india_microcap250.txt` | 250 | Micro-cap |
| MIDSMALL400 | `india_midsmall400.txt` | 400 | Mid + Small combined |

### India Sectors
| Alias | File | Description |
|---|---|---|
| NIFTY_PHARMA | `india_nifty_pharma.txt` | Pharma stocks |
| NIFTY_INFRA | `india_nifty_infra.txt` | Infrastructure |
| NIFTY_HEALTHCARE | `india_nifty_healthcare.txt` | Healthcare |
| NIFTY_ENERGY | `india_nifty_energy.txt` | Energy |
| DATACENTRE | `india_datacentre.txt` | Data centre theme |

### US
| Alias | File | Count | Description |
|---|---|---|---|
| SP500 | `us_sp500.txt` | 500 | S&P 500 |
| SP600 | `us_sp600_smallcap.txt` | 600 | S&P 600 Small Cap |
| RUSSELL2000 | `us_russell2000.txt` | 2000 | Russell 2000 |

### US Sectors
`us_sp500_technology.txt`, `us_sp500_healthcare.txt`, `us_sp500_financials.txt`,
`us_sp500_consumer_disc.txt`, `us_sp500_consumer_staples.txt`, `us_sp500_energy.txt`,
`us_sp500_industrials.txt`, `us_sp500_materials.txt`, `us_sp500_realestate.txt`,
`us_sp500_utilities.txt`, `us_sp500_communication.txt`

## TA Screener Universes

TA screener uses its own `data/indices.yaml` at:
`~/Documents/stock-guru/runtime/technical-analysis-screener/data/indices.yaml`

Key entries: NIFTY50, NIFTYNXT50, NIFTY_UNIVERSE (broad ~150 stocks).

## Adding a New Universe

1. Create `<name>.txt` in `canslim-screener/universes/` — one ticker per line (with .NS suffix for India)
2. For TA screener: add entry to `technical-analysis-screener/data/indices.yaml`
3. Guru screener auto-discovers any universe the CANSLIM screener can resolve

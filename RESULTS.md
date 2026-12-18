# RESULTS: U.S. Consumer Credit & Household Borrowing Monitor

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

All numbers below were computed by `python src/pipeline.py` from the raw FRED snapshot in `data/raw/`. Analysis window: **2024-01-01 to 2026-10-01** (34 months).

## Data cleaning log

- Frequency: **monthly** (warm-up from `2023-01-01`)
- Rows loaded (incl. warm-up): **47**
- Holiday / all-missing rows dropped: **0**
- Partial rows after common end date dropped: **1**
- Single-series gap values forward-filled: **0**
- Missing values remaining after cleaning: **0**
- Observations in 2024-2026 analysis window: **34**

## Period summary (2024-01-01 to 2026-10-01)

| Series | Start (Pre-2024) | Latest | 2024-2026 Change | Min (Date) | Max (Date) | Unusual Moves | Latest Trend |
|---|---|---|---|---|---|---|---|
| Total Consumer Credit (`TOTALSL`) | 4,988,226.0 | 5,224,398.2 | +4.73% | 4,947,229.6 (2024-12-01) | 5,224,398.2 (2026-10-01) | 6 | Uptrend |
| Revolving Credit (Cards) (`REVOLSL`) | 1,298,865.9 | 1,361,299.7 | +4.81% | 1,292,802.4 (2025-03-01) | 1,364,235.4 (2026-09-01) | 7 | Uptrend |
| Nonrevolving Consumer Credit (`NONREVSL`) | 3,689,360.0 | 3,863,098.5 | +4.71% | 3,650,264.0 (2024-12-01) | 3,863,098.5 (2026-10-01) | 11 | Uptrend |
| Bank Consumer Loans (`CONSUMER`) | 1,901.8 | 1,932.1 | +1.59% | 1,816.1 (2025-01-01) | 1,932.1 (2026-10-01) | 11 | Uptrend |
| Bank C&I Business Loans (`BUSLOANS`) | 2,764.8 | 2,995.8 | +8.35% | 2,657.3 (2025-04-01) | 2,995.8 (2026-10-01) | 7 | Uptrend |
| Bank Real Estate Loans (`REALLN`) | 5,532.1 | 5,856.9 | +5.87% | 5,554.7 (2024-01-01) | 5,856.9 (2026-10-01) | 16 | Uptrend |

## Calendar-year breakdown (2024, 2025, 2026 YTD)

| Series | Year | Observations | Start | End | Year Change | Unusual Moves | Up Flags | Down Flags |
|---|---|---|---|---|---|---|---|---|
| Total Consumer Credit | 2024 | 12 | 4,988,226.0 | 4,947,229.6 | -0.82% | 2 | 1 | 1 |
| Total Consumer Credit | 2025 | 12 | 4,947,229.6 | 5,098,809.8 | +3.06% | 1 | 1 | 0 |
| Total Consumer Credit | 2026 | 10 | 5,098,809.8 | 5,224,398.2 | +2.46% | 3 | 3 | 0 |
| Revolving Credit (Cards) | 2024 | 12 | 1,298,865.9 | 1,296,965.6 | -0.15% | 3 | 1 | 2 |
| Revolving Credit (Cards) | 2025 | 12 | 1,296,965.6 | 1,324,322.3 | +2.11% | 1 | 1 | 0 |
| Revolving Credit (Cards) | 2026 | 10 | 1,324,322.3 | 1,361,299.7 | +2.79% | 3 | 3 | 0 |
| Nonrevolving Consumer Credit | 2024 | 12 | 3,689,360.0 | 3,650,264.0 | -1.06% | 2 | 1 | 1 |
| Nonrevolving Consumer Credit | 2025 | 12 | 3,650,264.0 | 3,774,487.5 | +3.40% | 1 | 1 | 0 |
| Nonrevolving Consumer Credit | 2026 | 10 | 3,774,487.5 | 3,863,098.5 | +2.35% | 8 | 8 | 0 |
| Bank Consumer Loans | 2024 | 12 | 1,901.8 | 1,904.8 | +0.16% | 2 | 0 | 2 |
| Bank Consumer Loans | 2025 | 12 | 1,904.8 | 1,858.6 | -2.42% | 1 | 0 | 1 |
| Bank Consumer Loans | 2026 | 10 | 1,858.6 | 1,932.1 | +3.95% | 8 | 8 | 0 |
| Bank C&I Business Loans | 2024 | 12 | 2,764.8 | 2,771.0 | +0.22% | 2 | 0 | 2 |
| Bank C&I Business Loans | 2025 | 12 | 2,771.0 | 2,708.5 | -2.25% | 1 | 0 | 1 |
| Bank C&I Business Loans | 2026 | 10 | 2,708.5 | 2,995.8 | +10.61% | 4 | 4 | 0 |
| Bank Real Estate Loans | 2024 | 12 | 5,532.1 | 5,618.3 | +1.56% | 3 | 3 | 0 |
| Bank Real Estate Loans | 2025 | 12 | 5,618.3 | 5,734.9 | +2.08% | 6 | 6 | 0 |
| Bank Real Estate Loans | 2026 | 10 | 5,734.9 | 5,856.9 | +2.13% | 7 | 7 | 0 |

## Regime analysis (Revolving Credit terciles)

Tercile cut points computed from `REVOLSL` over the analysis window: Low <= **1316369.91**, Medium, High > **1338182.22**.

| Series | Regime | Observations | Avg Level | Avg Change | Avg |Change| | Unusual Moves | Share Flagged |
|---|---|---|---|---|---|---|---|
| Total Consumer Credit | Low | 12 | 5,023,718.0 | +0.04% | +0.45% | 1 | 8.3% |
| Total Consumer Credit | Medium | 11 | 5,060,693.8 | +0.18% | +0.18% | 3 | 27.3% |
| Total Consumer Credit | High | 11 | 5,140,948.1 | +0.20% | +0.22% | 2 | 18.2% |
| Revolving Credit (Cards) | Low | 12 | 1,304,442.0 | -0.12% | +0.62% | 1 | 8.3% |
| Revolving Credit (Cards) | Medium | 11 | 1,326,900.8 | +0.38% | +0.39% | 2 | 18.2% |
| Revolving Credit (Cards) | High | 11 | 1,350,761.1 | +0.19% | +0.47% | 4 | 36.4% |
| Nonrevolving Consumer Credit | Low | 12 | 3,719,276.0 | +0.10% | +0.46% | 2 | 16.7% |
| Nonrevolving Consumer Credit | Medium | 11 | 3,733,793.0 | +0.11% | +0.12% | 3 | 27.3% |
| Nonrevolving Consumer Credit | High | 11 | 3,790,187.0 | +0.20% | +0.20% | 6 | 54.5% |
| Bank Consumer Loans | Low | 12 | 1,839.7 | -0.32% | +0.67% | 2 | 16.7% |
| Bank Consumer Loans | Medium | 11 | 1,890.5 | +0.24% | +0.30% | 2 | 18.2% |
| Bank Consumer Loans | High | 11 | 1,915.9 | +0.27% | +0.32% | 7 | 63.6% |
| Bank C&I Business Loans | Low | 12 | 2,690.6 | -0.29% | +0.65% | 2 | 16.7% |
| Bank C&I Business Loans | Medium | 11 | 2,751.4 | +0.38% | +0.57% | 4 | 36.4% |
| Bank C&I Business Loans | High | 11 | 2,868.0 | +0.68% | +0.74% | 1 | 9.1% |
| Bank Real Estate Loans | Low | 12 | 5,650.5 | +0.16% | +0.16% | 5 | 41.7% |
| Bank Real Estate Loans | Medium | 11 | 5,660.8 | +0.18% | +0.19% | 6 | 54.5% |
| Bank Real Estate Loans | High | 11 | 5,740.9 | +0.16% | +0.16% | 5 | 45.5% |

# Market Briefing Memo: U.S. Consumer Credit & Household Borrowing Monitor

**As of 2026-10-01**  |  Prepared by Elliot Cassem

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

## Bottom line

As of **2026-10-01**, **Revolving Credit (Cards) (`REVOLSL`)** stood at **1,361,299.7**, a move of **+4.81%** since the end of 2023. Its moving-average trend currently reads **Uptrend**, with **7** unusual-move alerts flagged across the 34-month window.

## Current dashboard snapshot

- **Total Consumer Credit (`TOTALSL`)**: latest **5,224,398.2** (+4.73% since end-2023), range 4,947,229.6 to 5,224,398.2, currently in **Uptrend** (MA3: 5,211,597.6, MA6: 5,191,059.3).
- **Revolving Credit (Cards) (`REVOLSL`)**: latest **1,361,299.7** (+4.81% since end-2023), range 1,292,802.4 to 1,364,235.4, currently in **Uptrend** (MA3: 1,358,220.1, MA6: 1,355,200.8).
- **Nonrevolving Consumer Credit (`NONREVSL`)**: latest **3,863,098.5** (+4.71% since end-2023), range 3,650,264.0 to 3,863,098.5, currently in **Uptrend** (MA3: 3,853,377.5, MA6: 3,835,858.5).
- **Bank Consumer Loans (`CONSUMER`)**: latest **1,932.1** (+1.59% since end-2023), range 1,816.1 to 1,932.1, currently in **Uptrend** (MA3: 1,928.0, MA6: 1,915.8).
- **Bank C&I Business Loans (`BUSLOANS`)**: latest **2,995.8** (+8.35% since end-2023), range 2,657.3 to 2,995.8, currently in **Uptrend** (MA3: 2,966.6, MA6: 2,928.5).
- **Bank Real Estate Loans (`REALLN`)**: latest **5,856.9** (+5.87% since end-2023), range 5,554.7 to 5,856.9, currently in **Uptrend** (MA3: 5,842.5, MA6: 5,820.1).

## Extremes and risk alerts

- **Revolving Credit (Cards) period low**: 1,292,802.4 on **2025-03-01**.
- **Revolving Credit (Cards) period high**: 1,364,235.4 on **2026-09-01**.
- **Regime thresholds (Revolving Credit)**: Low <= **1316369.91**, High > **1338182.22**.

## What to watch

- Whether revolving credit card balances grow faster than nonrevolving installment loans.
- Whether commercial bank consumer and C&I lending shows signs of credit-standard tightening.

*Data: Federal Reserve Bank of St. Louis (FRED) series TOTALSL, REVOLSL, NONREVSL, CONSUMER, BUSLOANS, REALLN. Every figure is computed directly by `src/pipeline.py`; see `RESULTS.md`. Portfolio demonstration only; not investment advice.*

# Monitoring or Advising? Board Busyness, Valuation, and Financial Reporting Quality

## Research Question
Do busy independent directors (holding 3+ outside public board seats) weaken monitoring (lower profitability/valuation and higher accruals) or reflect director reputation and advising value? We also test whether board busyness predicts 12-month forward stock returns.

## Data Sources
Data were obtained from Wharton Research Data Services (WRDS) covering 22,556 U.S. public firm-year observations from 2007 to 2024:
- **ISS Directors (US)** for director independence and outside public board seats
- **Compustat Fundamentals Annual** for ROA, Tobin's Q, total accruals, firm size, leverage, and 2-digit SIC industry codes
- **CRSP Monthly Stock File & CRSP/Compustat Merged (CCM) Linking Table** for 12-month forward buy-and-hold stock returns

*(Raw WRDS datasets are excluded due to licensing restrictions.)*

## Methods
We construct firm-year board busyness measures (`busy_board` ≥ 50% and continuous `pct_busy_indep`), winsorize continuous financial ratios at the 1st and 99th percentiles, and estimate two-way fixed-effects panel regressions (`fixest`) with 2-digit SIC industry and fiscal-year fixed effects and firm-clustered (`gvkey`) standard errors.

## Main Findings
- The share of busy independent directors declined from ~11% in 2007 to ~5% in 2024; only 0.7% of firm-years meet the traditional 50% `busy_board` threshold.
- Continuous board busyness shows no significant ROA or forward-return penalty, a mild positive association with Tobin's Q (+0.293*, *p* < 0.10), and a small positive association with absolute accruals (+0.008*, *p* < 0.10).

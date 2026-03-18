# DeFi Fund Analytics — SQL + Power BI

### Real-World Analytics on AI-Generated On-Chain Fund Data

---

## What is a DeFi Fund?

A decentralized finance (DeFi) fund operates entirely on-chain — there are no bank accounts, no fiat cash flows, and no traditional fund administrator. All transactions, NAV calculations, fee accruals, and share issuances happen automatically through smart contracts on the Ethereum blockchain.

Key differences from a traditional fund:

| Traditional Fund | DeFi Fund |
|---|---|
| NAV calculated by administrator | NAV calculated by smart contract |
| Fees charged monthly or quarterly | Fees accrued every single day |
| Deposits settled in 2-3 days | Deposits settled in seconds |
| Audit relies on bank statements | Audit relies on on-chain transaction data |
| Share register maintained by custodian | Share register recorded on blockchain |

---

## Dataset(AI generated)

**867 daily on-chain snapshots** from fund inception through wind-up.

| Column | Description |
|---|---|
| `date` | Calendar date of each on-chain snapshot |
| `Net_price` | Net share price after fee deductions — what an investor actually owns per unit |
| `Gross_price` | Share price before fee deductions |
| `O/S_share` | Total shares outstanding on that date |
| `Gross_asset` | Total AUM — value of all assets held by the fund before fees |
| `Net Assets` | Total NAV — gross assets minus accrued fee liabilities |
| `Deposit_USD_Value` | USD value of investor deposits (positive) or redemptions (negative) |
| `Deposit_Shares` | New shares issued on deposit days or cancelled on redemption days |

**Fund lifecycle summary:**

- Inception: August 2023
- Wind-up: December 2025
- Total trading days tracked: 867
- Subscription events: 6 (across 5 months)
- Redemption events: 2
- Peak AUM: ~$14.9M
- Net capital raised: ~$7.2M

---

## Fee Structure

Fees are calculated using the **SAP (Standard Accrual Pricing) methodology** — accruing daily against Net Asset Value:

| Fee Type | Rate | Basis | Minimum |
|---|---|---|---|
| Investment Management Fee | 0.8% per annum | Net Asset Value ÷ 365 | None |
| Administration Fee | 0.2% per annum | Net Asset Value ÷ 365 | $12,000 per annum ($32.88/day) |

**Daily formula:**

```
Management Fee = Net Assets × 0.008 ÷ 365
Admin Fee      = MAX(Net Assets × 0.002 ÷ 365, 32.8767)
Total Daily Fee = Management Fee + Admin Fee
```

The minimum admin fee applies during early months when the fund's NAV was below the threshold at which 0.2% p.a. would generate $12,000 annually.

---

## SQL Analyses

All 8 queries were written in **SQLite** and tested in **DB Browser for SQLite**.

---

### Q1 — NAV Performance Over Time

**Question:** How did the fund's net asset value per share change over the full period?

**Audit Link:** Core NAV tracking — directly connected to NAV-linked expense verification and IFRS 13 fair value hierarchy compliance.

**SQL Concepts:** `FIRST_VALUE()` window function, `ORDER BY` within window, cumulative return calculation from inception.

```sql
SELECT
    date, Net_price, Gross_price,
    round(Gross_price - Net_price, 6) as Daily_Fee_Drag,
    round((Net_price - first_value(Net_price) OVER(ORDER by date)) /
          first_value(Net_price) OVER(ORDER by date) * 100, 4) AS Cumalative_return_PCT
FROM defi_fund
ORDER by date
```

**Output:** 867 rows. Daily NAV per share, fee drag per share, and cumulative return since inception anchored to Day 1 using `FIRST_VALUE()`.

**Key Finding:** The fund reached a peak cumulative return of approximately +125% before declining to +9% at wind-up — characteristic of a DeFi fund exposed to crypto market cycles.

---

### Q2 — Monthly NAV Summary

**Question:** What was the average, peak, and lowest NAV each month, and how volatile was each month?

**Audit Link:** Monthly NAV reporting is standard for fund administrators and auditors — this mirrors the monthly summary reviewed in the audit.

**SQL Concepts:** `STRFTIME()` for date grouping, `AVG()`, `MAX()`, `MIN()`, `GROUP BY`, volatility as range percentage of monthly low.

```sql
SELECT
    strftime('%Y-%m', date) as Months,
    round(avg(Net_price), 6) as Avg_NAV,
    Round(max(Net_price), 6) as Peak_NAV,
    round(min(Net_price), 6) as Lowest_NAV,
    Round(max(Net_price) - min(Net_price), 6) as Monthly_range,
    Round((max(Net_price) - min(net_price)) / min(Net_price) * 100, 2) as Monthly_Volatility_PCT
FROM defi_fund
GROUP by Months
ORDER by Months
```

**Output:** 29 monthly rows. Immediately shows which months were turbulent versus stable — useful context for explaining why certain audit periods required more complex valuations.

---

### Q3 — AUM Growth Tracking

**Question:** How did the fund's total asset base change day by day?

**Audit Link:** AUM tracking is the foundation of financial statement preparation for fund audits — total gross assets at each reporting date.

**SQL Concepts:** `LAG()` window function for day-over-day comparison, `FIRST_VALUE()` for inception-anchored growth percentage.

```sql
SELECT
    date,
    `O/S_share`,
    ROUND(Gross_asset, 2) AS AUM_USD,
    ROUND(Gross_asset - LAG(Gross_asset) OVER (ORDER BY date), 2) AS Daily_AUM_Change,
    ROUND((Gross_asset - FIRST_VALUE(Gross_asset) OVER (ORDER BY date)) /
           FIRST_VALUE(Gross_asset) OVER (ORDER BY date) * 100, 2) AS AUM_Growth_From_Inception_PCT
FROM defi_fund
ORDER BY date
```

**Output:** 867 rows. `LAG()` compares each day's AUM against yesterday's — one of the most commonly tested advanced SQL functions in finance interviews.

---

### Q4 — Monthly AUM Summary

**Question:** Which months saw the biggest growth in assets, and how did AUM open and close each month?

**Audit Link:** Fund growth reporting — directly relevant to financial statement note disclosures on AUM movement.

**SQL Concepts:** CTE, `FIRST_VALUE()` with `PARTITION BY` for monthly windows, `LAST_VALUE()` with explicit frame specification (`ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`), `DISTINCT` to deduplicate window function output.

```sql
WITH monthly AS (
    SELECT
        STRFTIME('%Y-%m', date) AS month,
        FIRST_VALUE(Gross_asset)
            OVER (PARTITION BY STRFTIME('%Y-%m', date) ORDER BY date) AS month_open_aum,
        LAST_VALUE(Gross_asset)
            OVER (PARTITION BY STRFTIME('%Y-%m', date) ORDER BY date
                  ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS month_close_aum
    FROM defi_fund
)
SELECT DISTINCT
    month,
    ROUND(month_open_aum, 2) AS aum_start_of_month,
    ROUND(month_close_aum, 2) AS aum_end_of_month,
    ROUND(month_close_aum - month_open_aum, 2) AS net_change,
    ROUND((month_close_aum - month_open_aum) / month_open_aum * 100, 2) AS growth_pct
FROM monthly
ORDER BY month
```

**Output:** 29 monthly rows. The `ROWS BETWEEN` frame specification is critical for `LAST_VALUE()` — without it, SQLite only looks up to the current row and returns the wrong value.

---

### Q5 — SAP Daily Fee Accrual

**Question:** What were the exact daily management and admin fees accrued, and how do they cumulate over the fund's life?

**Audit Link:** This is the core of what was audited — verifying that fees were correctly accrued at the specified rates against NAV every single day, with the admin fee minimum correctly applied.

**SQL Concepts:** CTE for two-step calculation, `COALESCE()` for NULL handling, `MAX()` within select for minimum fee logic, `NULLIF()` for division-by-zero protection, `SUM() OVER()` for running cumulative totals.

```sql
WITH daily_fees AS (
    SELECT
        date, Net_price, Gross_price, `O/S_share`, Gross_asset, `Net Assets`,
        ROUND(COALESCE(`Net Assets`, 0) * 0.008 / 365, 6) AS daily_mgmt_fee,
        ROUND(MAX(COALESCE(`Net Assets`, 0) * 0.002 / 365, 32.8767), 6) AS daily_admin_fee
    FROM defi_fund
)
SELECT
    date, Net_price, Gross_price, `O/S_share`, Gross_asset, `Net Assets`,
    daily_mgmt_fee, daily_admin_fee,
    ROUND(daily_mgmt_fee + daily_admin_fee, 6) AS total_daily_fee,
    ROUND((daily_mgmt_fee + daily_admin_fee) / NULLIF(`Net Assets`, 0) * 100, 6) AS daily_fee_drag_pct,
    ROUND(SUM(daily_mgmt_fee) OVER (ORDER BY date), 2) AS cumulative_mgmt_fee,
    ROUND(SUM(daily_admin_fee) OVER (ORDER BY date), 2) AS cumulative_admin_fee,
    ROUND(SUM(daily_mgmt_fee + daily_admin_fee) OVER (ORDER BY date), 2) AS cumulative_total_fee
FROM daily_fees
ORDER BY date
```

**Output:** 867 rows. The CTE separates the fee calculation from the aggregation — a necessary pattern because SQLite does not allow window functions nested inside other window functions.

---

### Q6 — Cumulative Fee Drag on Investor Returns

**Question:** By how much did fees reduce what investors actually received compared to gross fund performance?

**Audit Link:** IFRS 13 disclosure requirements — understanding how fee accruals affect NAV and what investors receive relative to gross performance.

**SQL Concepts:** `SUM() OVER (ORDER BY date)` for running cumulative sum, arithmetic on window function results, percentage calculation.

```sql
SELECT
    date,
    ROUND(Gross_price, 6) AS gross_price,
    ROUND(Net_price, 6) AS net_price,
    ROUND(Gross_price - Net_price, 6) AS daily_fee_drag,
    ROUND(SUM(Gross_price - Net_price) OVER (ORDER BY date), 6) AS cumulative_fee_drag,
    ROUND((Gross_price - Net_price) / Gross_price * 100, 4) AS fee_drag_pct
FROM defi_fund
ORDER BY date
```

**Output:** 867 rows. The near-identical gross and net price lines across all 867 days confirm that daily fee accrual was applied consistently at the correct rate throughout the fund's lifecycle — a disciplined and correctly implemented fee structure.

---

### Q7 — Capital Flows Analysis

**Question:** On which months did investors subscribe and redeem, and what were the total flows?

**Audit Link:** Deposit verification — auditing share issuance events and capital inflows is a core procedure in fund audits. This query automates the pattern analysis.

**SQL Concepts:** `CASE WHEN` for conditional aggregation, `COUNT(CASE WHEN...)` for conditional counting, `COALESCE()` for NULL-safe summation, `GROUP BY` on derived date column.

```sql
SELECT
    STRFTIME('%Y-%m', date) AS month,
    COUNT(CASE WHEN Deposit_USD_Value > 0 THEN 1 END) AS subscription_count,
    ROUND(SUM(CASE WHEN Deposit_USD_Value > 0 THEN Deposit_USD_Value ELSE 0 END), 2) AS total_subscriptions,
    COUNT(CASE WHEN Deposit_USD_Value < 0 THEN 1 END) AS redemption_count,
    ROUND(SUM(CASE WHEN Deposit_USD_Value < 0 THEN Deposit_USD_Value ELSE 0 END), 2) AS total_redemptions,
    ROUND(SUM(COALESCE(Deposit_USD_Value, 0)), 2) AS net_flow,
    ROUND(SUM(CASE WHEN Deposit_Shares > 0 THEN Deposit_Shares ELSE 0 END), 4) AS shares_issued,
    ROUND(SUM(CASE WHEN Deposit_Shares < 0 THEN Deposit_Shares ELSE 0 END), 4) AS shares_redeemed
FROM defi_fund
WHERE Deposit_USD_Value IS NOT NULL
GROUP BY month
ORDER BY month
```

**Output:** 7 rows — one per month with capital activity. 5 subscription months, 2 redemption months.

---

### Q8 — Fund Health Scorecard

**Question:** One single-row summary of the entire fund's life — all key metrics in one view.

**Audit Link:** This is the executive summary a fund manager or board would request — and what an auditor would verify at year-end.

**SQL Concepts:** CTE, scalar subqueries within aggregate query, `MIN()` and `MAX()` for date-anchored values, `ROUND()`, `COUNT(CASE WHEN...)`, combining window function results with aggregate functions across two layers.

```sql
WITH daily_fees AS (
    SELECT date, Net_price, Gross_asset, `Net Assets`, Deposit_USD_Value,
        ROUND(COALESCE(`Net Assets`, 0) * 0.008 / 365, 6) AS daily_mgmt_fee,
        ROUND(MAX(COALESCE(`Net Assets`, 0) * 0.002 / 365, 32.8767), 6) AS daily_admin_fee
    FROM defi_fund
)
SELECT
    (SELECT ROUND(Net_price, 6) FROM defi_fund ORDER BY date ASC LIMIT 1) AS nav_at_inception,
    ROUND(MAX(Net_price), 6) AS peak_nav_ever,
    (SELECT ROUND(Net_price, 6) FROM defi_fund ORDER BY date DESC LIMIT 1) AS current_nav,
    ROUND(((SELECT Net_price FROM defi_fund ORDER BY date DESC LIMIT 1) -
           (SELECT Net_price FROM defi_fund ORDER BY date ASC LIMIT 1)) /
           (SELECT Net_price FROM defi_fund ORDER BY date ASC LIMIT 1) * 100, 4) AS return_since_inception_pct,
    ROUND((MAX(Net_price) - (SELECT Net_price FROM defi_fund ORDER BY date DESC LIMIT 1)) /
           MAX(Net_price) * 100, 4) AS drawdown_from_peak_pct,
    (SELECT ROUND(Gross_asset, 2) FROM defi_fund ORDER BY date ASC LIMIT 1) AS aum_at_inception,
    ROUND(MAX(Gross_asset), 2) AS peak_aum,
    (SELECT ROUND(Gross_asset, 2) FROM defi_fund ORDER BY date DESC LIMIT 1) AS current_aum,
    ROUND(SUM(daily_mgmt_fee), 2) AS total_mgmt_fees_all_time,
    ROUND(SUM(daily_admin_fee), 2) AS total_admin_fees_all_time,
    ROUND(SUM(daily_mgmt_fee + daily_admin_fee), 2) AS total_fees_all_time,
    ROUND(SUM(CASE WHEN Deposit_USD_Value > 0 THEN Deposit_USD_Value ELSE 0 END), 2) AS total_capital_raised,
    ROUND(SUM(CASE WHEN Deposit_USD_Value < 0 THEN Deposit_USD_Value ELSE 0 END), 2) AS total_capital_redeemed,
    ROUND(SUM(COALESCE(Deposit_USD_Value, 0)), 2) AS net_capital_raised,
    COUNT(CASE WHEN Deposit_USD_Value > 0 THEN 1 END) AS days_with_deposits,
    MIN(date) AS fund_start_date,
    MAX(date) AS latest_date,
    COUNT(*) AS total_days_tracked
FROM daily_fees
```

**Output:** 1 row. The dashboard headline.

---

## SQL Concepts Reference

| Concept | Used In | What It Does |
|---|---|---|
| `FIRST_VALUE()` | Q1, Q3, Q4 | Returns first value in a window ordered by date |
| `LAST_VALUE()` | Q4 | Returns last value — requires explicit frame spec |
| `LAG()` | Q3 | Returns previous row's value for day-over-day comparison |
| `SUM() OVER()` | Q5, Q6 | Running cumulative total across ordered rows |
| `PARTITION BY` | Q4 | Resets window for each month independently |
| `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` | Q4 | Forces `LAST_VALUE` to see entire partition |
| `CTE (WITH ... AS)` | Q4, Q5, Q8 | Two-step computation — calculate first, aggregate second |
| `STRFTIME()` | Q2, Q4, Q7 | SQLite date formatting — extracts Year-Month |
| `COALESCE()` | Q5, Q7, Q8 | Replaces NULL with 0 |
| `NULLIF()` | Q5 | Returns NULL if denominator is 0 — prevents division crash |
| `CASE WHEN` | Q7, Q8 | Conditional aggregation — split positive/negative flows |
| Scalar subquery | Q8 | Fetches single value (first/last row) within aggregate query |

---

## Power BI Dashboard

Built in **Power BI Desktop** on a dark theme (`#0D1117`) — matching DeFi and crypto finance conventions.

**6 Visuals:**

| Visual | Type | Data Source |
|---|---|---|
| Fund Scorecard | 4 Card visuals | Q8 |
| NAV Over Time | Line Chart | Q1 |
| Cumulative Return | Area Chart | Q1 |
| AUM Growth | Line + Clustered Column | Q3 |
| Monthly Fee Split | Stacked Bar | Q5 |
| Capital Flows | Waterfall Chart | Q7 |

**Design choices:**
- NAV gross line: `#9E9E9E` (grey) — background reference
- NAV net line: `#00E676` (green) — investor return
- AUM line: `#00E676` (green)
- Daily AUM change bars: `#378ADD` (blue)
- Subscription bars: `#00E676` (green)
- Redemption bars: `#E24B4A` (red)
- Fee split management: `#378ADD` (blue)
- Fee split admin: `#EF9F27` (amber)

---

## Repository Structure

```
defi-fund-sql-analytics/
│
├── README.md
│
├── database/
│   └── DB.db                        ← SQLite database (867 rows)
│
├── queries/
│   ├── Q1_nav_performance.sql
│   ├── Q2_monthly_nav.sql
│   ├── Q3_aum_growth.sql
│   ├── Q4_monthly_aum.sql
│   ├── Q5_sap_fees.sql
│   ├── Q6_fee_drag.sql
│   ├── Q7_capital_flows.sql
│   └── Q8_fund_scorecard.sql
│
├── data/
│   ├── Q1.xlsx                      ← NAV Performance
│   ├── Q2.xlsx                      ← Monthly NAV
│   ├── Q3.xlsx                      ← AUM Growth
│   ├── Q4.xlsx                      ← Monthly AUM
│   ├── Q5.xlsx                      ← SAP Fees
│   ├── Q6.xlsx                      ← Fee Drag
│   ├── Q7.xlsx                      ← Capital Flows
│   └── Q8.xlsx                      ← Fund Scorecard
│
└── dashboard/
    ├── dashboard_screenshot.png
    └── dashboard.pdf
```

---

## Tools

| Tool | Purpose |
|---|---|
| SQLite | Database engine |
| DB Browser for SQLite | Query development and testing |
| Python (pandas) | Data preparation |
| Power BI Desktop | Dashboard and visualisation |

---

[LinkedIn](https://linkedin.com/in/karanveer2005/) | 


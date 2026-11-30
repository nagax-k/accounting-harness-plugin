---
name: flux-analysis
description: Variance (flux) analysis of the QuickBooks Online P&L and balance sheet against the prior period and prior year, flagging lines that move more than 15% and more than $250 and explaining the cause from the underlying transactions. Use for flux, variance, "why did X go up", month-over-month review, or the statements step of the close.
---

# Flux analysis

## Start

1. `company_get_context` → `realm_id`, `server_date`, fiscal year start.
2. `company_resolve {provider: "quickbooks", external_id: realm_id}` → `company_id`.
3. `skills_get {slug: "flux-analysis", company_id}`; `brain_read {company_id}` (seasonality, known events,
   policies).
4. Thresholds: flag when |change| > `variance_flag_percent` (default 15%) **and** |change| >
   `variance_flag_minimum` (default 250) — both must be true.

## Pull the numbers

- P&L: `reports_profit_and_loss {period: {start, end}, compare: {prior_period: true, prior_year: true,
  change: true, pct_change: true}}`.
- Balance sheet: `reports_balance_sheet` with `compare.prior_period` (pass start and end).
- Do arithmetic on values, not display cells. Watch parent/child account rows: use the leaf rows and the
  "Total <parent>" rows, not both.

## Explain each flagged line

1. Pull the detail: `reports_run` ProfitAndLossDetail for the account and both periods, or
   `transactions_search_lines {account_ids: [id], date_from, date_to}`.
2. Find the driver: new or missing vendor/customer, one-off large transaction, timing (bill booked in the
   wrong month, missed accrual), reclass between accounts, price/volume change, payroll period count
   (4 vs 5 pay dates).
3. Write the explanation as the cause, with the transaction(s): "Up 4,820 (38%): Acme annual license 5,100
   billed 10/03 expensed in full — likely a prepaid; proposing a 12-month schedule."
4. A cause that is an error (missed accrual, wrong account, wrong period) becomes a proposed correction:
   in a close, `close_propose_entry`; otherwise a human task.

## Output

Table: account, current, comparison, $ change, % change, explanation. Below-threshold lines are not listed.
In a close: put the table in the statements item note (`close_update_item`). Log with `activity_log`.

Never invent a reason. "Unexplained — needs client input" + a client task is a valid answer.

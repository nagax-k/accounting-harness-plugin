---
name: accounting-schedules
description: Build and roll forward accounting schedules — prepaid expenses, accrued expenses, deferred revenue and fixed-asset depreciation — in the Accounting Harness, tie them to the QuickBooks balance sheet and propose the monthly journal entries. Use when the user mentions prepaids, amortization, accruals, deferred revenue, depreciation, a schedule, or during the accruals and depreciation steps of the close.
---

# Accounting schedules

Schedules live in the portal (`schedules_*` tools). They never post to QuickBooks by themselves:
each month's line becomes a **proposed** journal entry on the close, a person approves it,
then it is posted and the line is marked posted.

## Start

1. `company_get_context` → `realm_id`, `books_closed_through`, `server_date`.
2. `company_resolve {provider: "quickbooks", external_id: realm_id}` → `company_id`.
3. `skills_get {slug: "accounting-schedules", company_id}`.
4. `brain_read {company_id, section: "capitalisation"}` (threshold, useful lives, method) and
   `{section: "policies"}` (prepaid threshold, accrual policy).

## Schedule types

| type | Balance account | P&L account | Monthly entry |
|---|---|---|---|
| `prepaid` | Prepaid Expenses (Other Current Asset) | expense | Dr expense / Cr prepaid |
| `accrual` | Accrued Liabilities (Other Current Liability) | expense | Dr expense / Cr accrued (auto-reverse next month) |
| `deferred_revenue` | Deferred Revenue (Other Current Liability) | income | Dr deferred revenue / Cr income |
| `depreciation` | Accumulated Depreciation (Fixed Asset, contra) | Depreciation Expense | Dr depreciation / Cr accumulated depreciation |
| `custom` | any | any | as defined |

## Create a schedule

1. Find the source: the bill, expense or invoice (`transactions_search`, `transactions_get`), e.g. an annual
   insurance bill posted to Prepaid Insurance, or a fixed-asset purchase over the capitalisation threshold.
2. Find account ids with `accounts_search` (never guess). Confirm the balance account is the one the source
   transaction hit.
3. Confirm with the user: name, total, start period, months (useful life × 12 for depreciation;
   straight-line unless the brain says otherwise), accounts.
4. `schedules_create {company_id, type, name, balance_account_id, balance_account_name, expense_account_id,
   expense_account_name, total_amount, start_period, months}`. The portal generates the monthly lines
   (straight-line, last line absorbs rounding).

## Monthly roll-forward (in the close)

1. `schedules_list {company_id}`; for each active schedule `schedules_read {schedule_id}` → the line for the
   close period.
2. Group lines by account pair and propose one entry per schedule type with
   `close_propose_entry {close_run_id, txn_date: <period end>, memo: "<type> — <period>", reasoning:
   "<schedule names and amounts>", lines}`. Accruals: set `auto_reverse_on` to the first day of the next period.
3. After the reviewer approves and you post (`transactions_create`), mark each line with
   `schedules_mark_posted {line_id, qb_txn_id}`.

## Tie-out

For each balance account, compare the schedule's remaining balance at period end to QuickBooks:
`accounts_balances {group: "BalanceSheet", basis: <company basis>, date_to: <period end>}` or
`reports_balance_sheet`. Any difference → find the transaction that hit the account but has no schedule
(new prepaid, new asset) or a posted line missing in QuickBooks. Note the tie-out (both numbers and the
difference) on the close item.

## Never

- Post a schedule entry that is not approved.
- Change a schedule line in a closed period; correct it in the first open period.
- Store balances in the AI brain.

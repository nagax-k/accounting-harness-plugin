---
name: month-end-close
description: Run a QuickBooks Online month-end close through the Accounting Harness — six steps (reconcile, AP/AR, accruals, depreciation, statements, trial balance), the company's own checklist, proposed adjusting entries and a close sheet for a person to sign. Use when the user asks to close a month, prepare the close, check close status or resume a close.
---

# Month-end close

The close runs in the portal as a **close run** for one company and one period (`YYYY-MM`).
You prepare; a senior accountant or admin signs off in the portal. You never sign off.

Default preferences (the company's skill override or AI brain may change them):
`close_by_business_day: 5`, `variance_flag_percent: 15`, `variance_flag_minimum: 250`,
`aging_flag_days: 30`, `post_approved_reversals: yes`.

## 0. Start

1. `company_get_context` → `realm_id`, `books_closed_through`, `server_date`, features.
2. `company_resolve {provider: "quickbooks", external_id: realm_id}` → `company_id`.
3. `skills_get {slug: "month-end-close", company_id}` → follow the override if there is one.
4. `brain_read {company_id}` — especially `procedures`, `policies`, `capitalisation` and `notes`
   (who reviews, where the depreciation schedule lives, close rules).
5. Period: the user's, else the previous calendar month from `server_date`. If the period end is on or
   before `books_closed_through`, the period is closed — say so and stop.
6. `close_start {company_id, period}` — resumes an existing run; otherwise copies the company's active
   checklist into a new run. `close_read {company_id, period}` for the items under each step.

Work each step below and its checklist items. Record every item with
`close_update_item {item_id, status: done | skipped | blocked, note, evidence}` — first person,
specific ("I reconciled Chase Checking x1234 to the 10/31 statement, ending balance 48,210.55,
difference 0.00"). Items owned by a person (`owner: reviewer | client`) stay theirs: do not mark them.

## Step 1 — Reconcile (`reconcile`)

- `reconciliation_list_accounts` (or `accounts_search {types: ["Bank","Credit Card"]}`) for every bank
  and card account. Follow **bank-reconciliation** for each.
- Bank feed first: `bank_feed_list_connections` — pending rows dated in the period must be categorized
  (**bank-feed-categorize**) before the account can reconcile.
- The step passes only when every account is reconciled **and finished in QuickBooks**
  (`reconciliation_history` shows the period). A prepared reconciliation is not a finished one;
  missing statements → item `blocked` + a client task (`tasks_create {assignee_type: "client"}`).
- Also check Undeposited Funds and any clearing accounts are zero or explained (`accounts_balances`
  with `group: "BalanceSheet"`).
- Payment processors (Square, Stripe, PayPal): clear each processor clearing account with
  **payment-processor-to-quickbooks**; the balance left must equal payouts in transit.
- Corporate cards (Ramp, Brex, Mercury): code and reconcile them with **spend-cards-to-quickbooks**,
  using the spend tool's statement; missing receipts become client tasks.

## Step 2 — AP and AR (`ap_ar`)

- `reports_run` AgedPayables and AgedReceivables as of period end (see **ar-ap-review**).
- Tie A/P and A/R totals to the balance sheet (`reports_balance_sheet` as of period end).
- Flag items older than `aging_flag_days`, credits not applied, bills/invoices dated outside the period
  that belong in it, and negative balances. Each flag → item note or a human task.

## Step 3 — Accruals and deferrals (`accruals`)

1. **Reverse last month's approved accruals first.** `close_read` for the prior period, find entries with
   `auto_reverse_on` in this period and status `posted`. Check they are not already reversed
   (`transactions_search {types: ["JournalEntry"], text: <memo>}`). If `post_approved_reversals` is yes,
   post the reversal with `transactions_create` (JournalEntry, swapped debits/credits, memo
   "Reversal of …") after telling the user; otherwise propose it.
2. Roll forward the schedules: **accounting-schedules** (prepaids, accruals, deferred revenue).
   Book the period's payroll and accrue earned-but-unpaid payroll with **payroll-journal**
   (Gusto or QuickBooks Payroll).
3. Propose new accruals with `close_propose_entry {close_run_id, txn_date: <period end>, memo, reasoning,
   lines, auto_reverse_on: <first day of next period>}`. Reasoning in the first person with the source
   (recurring vendor with no bill yet, payroll days, contract, AI brain rule).

## Step 4 — Depreciation (`depreciation`)

- Work from the approved depreciation schedule (`schedules_list` type `depreciation`; AI brain tells you
  if it lives elsewhere). Allow for additions (fixed-asset purchases this period over the
  capitalisation threshold — `transactions_search {account_ids: [<fixed asset accounts>]}`), disposals
  and fully depreciated assets.
- Prior months' depreciation entries are a comparison, not the source.
- Propose the entry with `close_propose_entry`.

## Step 5 — Statements (`statements`)

- `reports_profit_and_loss {period: {start, end}, compare: {prior_period: true, change: true, pct_change: true}}`
  and `reports_balance_sheet` as of period end (`compare.prior_period`).
- Run **flux-analysis**: every line over `variance_flag_percent` **and** `variance_flag_minimum` gets an
  explanation (cause, not restatement of the number). Observations explain; they do not block.
- Sanity checks: no negative asset/liability balances without reason, retained earnings rolled,
  Opening Balance Equity = 0, Ask My Accountant / Uncategorized Income/Expense = 0.

## Step 6 — Trial balance (`trial_balance`)

- `reports_trial_balance` as of period end; confirm debits = credits.
- Re-check anything changed after you started: `changes_list {since: <close start time>}` — new or edited
  transactions dated in the period mean the related step must be re-checked.

## 7. Submit

1. `close_entries_list {close_run_id}` — every proposed entry has reasoning and balances.
2. `close_submit {close_run_id, summary}` — first-person summary: what is done, what is blocked, proposed
   entries (count and total), flux highlights, open client requests. This moves the run to `in_review`.
3. Tell the user the reviewer must approve entries and sign off in the portal.

## 8. After review

- For each entry the reviewer `approved`: post with `transactions_create` (JournalEntry), then
  `close_mark_entry_posted {entry_id, qb_txn_id}`. Never re-post an entry already `posted`.
- Rejected entries: read the reviewer's comment; save the durable reason with `brain_write` (section `notes`).
- Closing the books in QuickBooks (`company_close_books {close_through}`) only when a person asks after sign-off.

## 9. Improve the checklist

Compare what this close actually needed with the checklist. Propose additions/removals to the user
(and create a human task "Checklist change proposal" with the diff). Only admins/senior accountants
change the checklist in the portal.

## Never

- Post a new adjusting entry before it is approved.
- Change anything dated in a closed period.
- Mark a person-owned item, or sign off.

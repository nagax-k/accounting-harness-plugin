---
name: bank-reconciliation
description: Reconcile a QuickBooks Online bank or credit card account to its statement using the QuickBooks Labs reconciliation tools, explain any difference and finish only with the user's approval. Use when the user asks to reconcile an account, during the month-end close reconcile step, or when a reconciliation is out of balance.
---

# Bank and card reconciliation

## Start

1. `company_get_context` → `realm_id`, `books_closed_through`.
2. `company_resolve {provider: "quickbooks", external_id: realm_id}` → `company_id`.
3. `skills_get {slug: "bank-reconciliation", company_id}`; `brain_read {company_id, section: "procedures"}`.

## Inputs you need

- The account (`reconciliation_list_accounts`) and its last reconciled date and balance
  (`reconciliation_history`).
- The statement: **ending date and ending balance** from the bank statement. If the user or the
  portal (a document on the close item) does not provide them, do not invent them: mark the close item
  `blocked` and create a client task (`tasks_create {assignee_type: "client", title: "Statement needed:
  <account> <period>"}`).

## Steps

1. **Feed first.** Pending bank-feed rows dated on or before the statement date must be categorized or
   matched (**bank-feed-categorize**) or the reconciliation will not tie.
2. **Begin** with `reconciliation_begin` (account, statement ending date, ending balance; plus service
   charge / interest only if on the statement). If a reconciliation is already in progress, `reconciliation_get`
   and continue it rather than starting another.
3. **Clear lines.** `reconciliation_list_lines`; clear the lines that appear on the statement with
   `reconciliation_set_cleared`. Match on amount and date; check numbers settle ties.
4. **Read the difference** with `reconciliation_review` / `reconciliation_get`.
   - 0.00 → go to step 6.
   - Not zero → step 5.
5. **Investigate a difference** (never force it with an adjustment):
   - Transactions in the statement but not in QuickBooks → feed rows still pending, or missing entries.
   - Transactions in QuickBooks not on the statement → outstanding checks/deposits (fine) or duplicates
     (`transactions_search` same amount ±3 days).
   - A previously reconciled transaction changed: compare `reconciliation_history` opening balance to the
     prior statement's ending balance; `changes_list` for edits to cleared transactions.
   - Transposition: difference divisible by 9.
   - Sign errors: difference = 2 × a transaction amount.
   Report findings; fixes are proposed to the user (and, in a close, as entries via `close_propose_entry`).
6. **Finish** with `reconciliation_finish` **only after the user's yes**. Then confirm with
   `reconciliation_history`.
7. If the user wants to abandon: `reconciliation_cancel`. Undo a finished one (`reconciliation_undo`) only
   when a person explicitly asks.

## Record

- In a close: `close_update_item {item_id, status: "done", note: "<account> reconciled through <date>,
  ending balance <x>, difference 0.00, <n> outstanding items totalling <y>", evidence: <statement ref>}`.
- `activity_log {company_id, action: "account_reconciled", summary}`.

## Never

- Reconcile into a closed period, or change cleared transactions in a closed period.
- Enter a balancing adjustment to make a reconciliation tie.

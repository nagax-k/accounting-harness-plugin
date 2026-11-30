---
name: ar-ap-review
description: Review accounts receivable and accounts payable aging in QuickBooks Online — tie to the balance sheet, flag items past due over 30 days, unapplied credits and payments, and wrong-period documents, then create follow-up tasks. Use for AR/AP review, collections follow-up, aging questions, or the AP/AR step of the month-end close.
---

# AR / AP review

## Start

1. `company_get_context` → `realm_id`, `server_date`.
2. `company_resolve {provider: "quickbooks", external_id: realm_id}` → `company_id`.
3. `skills_get {slug: "ar-ap-review", company_id}`; `brain_read {company_id, section: "customers"}` and
   `{section: "vendors"}` (payment terms, known disputes, collection contacts).
4. As-of date: period end in a close; otherwise `server_date`. Flag threshold: `aging_flag_days`
   (default 30) unless the override says otherwise.

## Receivables

1. `reports_run` AgedReceivables (summary and detail) as of the date.
2. Tie total A/R to the balance sheet (`reports_balance_sheet` as of the same date). A difference usually
   means a journal entry hit A/R without a customer — find it with `transactions_search_lines` on the A/R account.
3. Flag:
   - Invoices past due > `aging_flag_days` (list customer, invoice number, due date, open balance).
   - Unapplied payments and credit memos (`transactions_search {types: ["Payment","CreditMemo"], status: "open"}`)
     — usually should be applied to an open invoice of the same customer.
   - Negative customer balances.
   - Undeposited Funds sitting longer than a week.
   - Invoices dated after period end for work done in the period (or the reverse) — cut-off.

## Payables

1. `reports_run` AgedPayables (summary and detail).
2. Tie total A/P to the balance sheet.
3. Flag:
   - Bills past due > `aging_flag_days`.
   - Unapplied vendor credits and bill payments.
   - Possible duplicate bills (same vendor, same amount, within 15 days, or same reference number).
   - Bills paid outside A/P (an expense to the same vendor for the same amount as an open bill) —
     the bill should be closed, not left open.
   - Debit balances on vendors.

## Output

- A short table per side: bucket totals (current, 1–30, 31–60, 61–90, 90+), tie-out difference, flags.
- For each flag needing action: `tasks_create {company_id, assignee_type: "human" | "client", title, description}`
  (client tasks for collection or missing-bill questions; human tasks for accounting fixes).
- Never apply payments, write off balances or void documents without the user's explicit yes.
- In a close: `close_update_item` on the AP/AR items with the tie-out numbers.
- `activity_log {company_id, action: "ar_ap_reviewed", summary}`.

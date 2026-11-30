---
name: payroll-journal
description: Book payroll in QuickBooks Online from Gusto (or QuickBooks Payroll) — read the period's payroll runs from the official MCP, build the payroll journal (gross wages by department, employer taxes, benefits, deductions, net pay, tax liabilities), tie net pay and tax payments to the bank, propose the entry for approval and accrue earned-but-unpaid payroll at month end. Use when the user asks to record payroll, reconcile payroll liabilities or accrue payroll. Never runs or approves payroll.
---

# Payroll journal

Payroll systems pay people; the books need the **expense by department**, the **liabilities** and the
**cash** to agree. Read only, through the official MCP:

| Source | Server | What to read |
|---|---|---|
| Gusto | `gusto` | Payrolls for the period (pay period, check date), per-employee earnings, employee and employer taxes, benefits, deductions, net pay, department |
| QuickBooks Payroll | `quickbooks-labs` (`qbo_payroll_*`) | Submitted payrolls, payslips, company taxes and deductions |

**Never run, submit, preview-to-submit, cancel or approve payroll.** Approving a payroll run is always a
person's decision in the payroll system. Employee personal data stays out of memos, tasks and the brain.

## 0. Start

1. `company_get_context` → `realm_id`, `books_closed_through`, `server_date`.
2. `company_resolve {provider: "quickbooks", external_id: realm_id}` → `company_id`; `not_linked` →
   **link-company**, stop.
3. `skills_get {slug: "payroll-journal", company_id}`.
4. `brain_read {company_id, section: "procedures"}` and `{section: "policies"}`: payroll method
   (one JE per payroll vs. per month), department → class/location or account mapping, accounts for:
   wages (by department), employer payroll taxes, benefits expense, net pay clearing (or bank),
   federal/state withholding payable, employer tax payable, benefits/deductions payable (401k, health),
   accrued payroll. Missing → propose, ask, `brain_write`.
5. If QuickBooks Payroll is on for this company (payroll tools return data), check whether payroll
   already posts to the books automatically. If it does, **don't journal it again**; only tie out and
   accrue.

## 1. Pull the period's payrolls

For each payroll with a **check date** in the period: gross earnings by department and type (regular,
overtime, bonus, commission), employee taxes withheld, employer taxes (FICA, FUTA, SUTA), employee
deductions (pre-/post-tax), employer benefit contributions, net pay, reimbursements.

Foot it: `gross − employee taxes − deductions + reimbursements = net pay`, per payroll. If it doesn't
foot, stop and report.

## 2. Check what's already booked

`transactions_search {text: "payroll", date_from, date_to}` and the payroll liability accounts'
activity. The payroll provider's bank withdrawals (net pay, taxes, benefits) are usually already in the
bank feed: they should be **matched to the liability / clearing accounts**, not expensed again.

## 3. Propose the payroll journal

Per payroll (or per month, per brain), dated the check date:

| Line | Debit | Credit |
|---|---|---|
| Wages expense, by department | gross wages | |
| Employer payroll tax expense | employer taxes | |
| Employer benefits expense | employer contributions | |
| Net pay clearing (or bank) | | net pay |
| Withholding payable (fed / state / local) | | employee taxes |
| Employer tax payable | | employer taxes |
| Deductions / benefits payable | | employee deductions + employer contributions |

In a close: `close_propose_entry {close_run_id, txn_date, memo: "Payroll <check date>", reasoning,
lines}` citing the payroll totals (no employee names). Outside a close: show the entry and get a yes
before `transactions_create`.

## 4. Tie to cash

- Net pay withdrawal(s) in the bank feed → match to net pay clearing (`bank_feed_get_match_candidates`,
  then a match proposal via `bank_feed_categorize`; post on yes).
- Tax and benefit remittances → match to the payable accounts.
- At period end, each payroll liability account should hold only amounts not yet remitted. Explain any
  other balance; create a human task rather than plugging it.

## 5. Accrue earned, unpaid payroll (month end)

If the last pay period ends after the month end, or employees worked days in the month that are paid in
the next month: accrue wages (and employer taxes) for those days.

- Estimate: the matching payroll's gross wages ÷ working days in its pay period × days worked in the
  month (state the method and numbers).
- `close_propose_entry` dated the last day of the month, Dr wages / employer tax expense, Cr accrued
  payroll, with `auto_reverse_on` = first day of next month.

## 6. Record

- `close_update_item` for the payroll item with evidence (payrolls booked, liabilities tied, accrual).
- `activity_log {company_id, action: "payroll.journaled", summary}` (totals only, no names).

## Never

- Run, submit, approve or change payroll.
- Journal payroll that QuickBooks Payroll already posted.
- Put employee names, SSNs, salaries or bank details in memos, tasks, activity or the brain.
- Post before approval, or in a closed period.

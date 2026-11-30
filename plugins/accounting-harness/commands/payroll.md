---
description: Book the period's payroll from Gusto (or QuickBooks Payroll), tie it to cash and accrue unpaid payroll (optional period)
argument-hint: "[YYYY-MM]"
---

Use the **payroll-journal** skill (and **harness-operating-guide** rules).

Period: $ARGUMENTS
If no period is given, use the previous calendar month from `server_date` in `company_get_context`.

Never run, submit or approve payroll. Propose the journal and accrual; post only after approval.

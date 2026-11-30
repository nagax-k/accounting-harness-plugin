---
description: Run or resume the month-end close for the current QuickBooks company (optional period YYYY-MM)
argument-hint: "[YYYY-MM]"
---

Use the **month-end-close** skill (and **harness-operating-guide** rules) to run or resume the month-end close.

Period: $ARGUMENTS
If no period was given, use the previous calendar month from `server_date` in `company_get_context`.

Before any QuickBooks write, tell me the company name and realm id and wait for my yes.
Propose adjusting entries on the close; do not post them until they are approved in the portal.

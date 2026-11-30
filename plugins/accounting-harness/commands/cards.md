---
description: Code and reconcile Ramp / Brex / Mercury card spend in QuickBooks, and request missing receipts (optional tool and period)
argument-hint: "[ramp|brex|mercury] [YYYY-MM]"
---

Use the **spend-cards-to-quickbooks** skill (and **harness-operating-guide** rules).

Arguments: $ARGUMENTS
If no tool is given, check which spend servers are connected for this company and ask which to do.
If no period is given, use the previous calendar month from `server_date` in `company_get_context`.

Record categorizations as proposals and open the review card; post only after my yes.

---
description: Record Square / Stripe / PayPal activity through a clearing account and match payouts to bank deposits (optional processor and period)
argument-hint: "[square|stripe|paypal] [YYYY-MM]"
---

Use the **payment-processor-to-quickbooks** skill (and **harness-operating-guide** rules).

Arguments: $ARGUMENTS
If no processor is given, check which processor servers are connected and linked for this company and ask which to do.
If no period is given, use the previous calendar month from `server_date` in `company_get_context`.

Show me the daily summaries and payout matches as a table before anything is posted, and wait for my yes.

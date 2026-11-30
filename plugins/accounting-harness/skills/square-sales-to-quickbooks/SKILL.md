---
name: square-sales-to-quickbooks
description: Bring Square sales into QuickBooks Online the accountant's way — read Square payments, refunds, fees and payouts through the official Square MCP, build a daily sales summary, match payouts to bank deposits and propose the summary entries. Use when the client sells through Square and the user asks to record Square sales, reconcile Square payouts, or explain Square deposits.
---

# Square → QuickBooks

> The shared method for all processors (clearing account, summary entries, payout matching, tie-out)
> lives in **payment-processor-to-quickbooks**. Follow it; this skill adds the Square specifics below:
> endpoint names, tips, gift cards and locations.

Square is read through the **official Square MCP** (`square` server; the user signs in with OAuth).
Square's MCP exposes its API generically: use its service-info tool to see the endpoints and its
API-request tool to call them (e.g. Payments `ListPayments`, Refunds `ListPaymentRefunds`,
Payouts `ListPayouts` / `ListPayoutEntries`, Orders `SearchOrders`, Locations `ListLocations`).
Use read-only calls only. Never create, refund or cancel anything in Square.

## Start

1. `company_get_context` → `realm_id`, `books_closed_through`.
2. `company_resolve {provider: "quickbooks", external_id: realm_id}` → `company_id`. Check the company also
   has a Square link (`company_resolve {provider: "square", external_id: <merchant or location id>}`); if not,
   run **link-company**.
3. `skills_get {slug: "square-sales-to-quickbooks", company_id}`.
4. `brain_read {company_id, section: "procedures"}` — the firm's Square method: **summary entries**
   (default) vs. sales receipts, which accounts (Square clearing, sales, sales tax payable, tips payable,
   merchant fees, refunds/returns, gift card liability), and the Square location → class/location mapping.
   If the brain has no Square procedure, propose one to the user and save it with `brain_write`.

## Method (clearing account, recommended)

Square deposits net of fees and refunds, days after the sale. Record gross sales through a
**Square Clearing** (Other Current Asset / Bank) account so each payout clears it:

1. **Daily summary** for each business day (location time zone): gross sales, discounts, sales tax, tips,
   gift cards sold/redeemed, refunds, processing fees, and payment-method totals (card, cash, other).
   Build it from Payments + Refunds (and Orders for tax/discount splits). Cash tenders go to
   Undeposited Funds/cash, not clearing.
2. **Propose a journal entry per day** (or per week if the brain says so):
   Dr Square Clearing (card net of nothing — gross card tenders), Dr Cash/Undeposited (cash tenders),
   Dr Discounts, Dr Refunds/Returns, Cr Sales (by category if mapped), Cr Sales Tax Payable, Cr Tips Payable.
   Fees: Dr Merchant Fees / Cr Square Clearing, dated with the payout.
   Debits must equal credits; the day's net must equal Square's net for that day.
   In a close: `close_propose_entry`. Outside a close: show the entry and ask for a yes before
   `transactions_create`.
3. **Payouts**: for each Square payout, find the bank-feed deposit of the same amount
   (`bank_feed_list_transactions {direction: "in", text: "SQUARE"}`) and record it as a transfer from
   Square Clearing to the bank (`bank_feed_categorize` action `transfer` / `categorize` to Square Clearing),
   proposed and posted only after the user's yes.
4. **Tie-out**: Square Clearing balance at period end = sales recorded but not yet paid out (in-transit
   payouts). Any other balance → find the missing day or payout.

## Checks before proposing

- Sales tax in Square equals the tax you credit; Square tax settings ≠ QuickBooks sales-tax agency
  setup is a finding to report, not to fix.
- No duplicate days: `transactions_search {types: ["JournalEntry"], text: "Square <date>"}` before proposing.
- Nothing dated on or before `books_closed_through`.

Log with `activity_log {company_id, action: "square_summary", summary}`.

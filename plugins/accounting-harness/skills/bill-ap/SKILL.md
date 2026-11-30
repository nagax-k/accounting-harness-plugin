---
name: bill-ap
description: LIMITED / PLANNED — BILL (bill.com) accounts payable support. BILL has no official live-data MCP yet, only an API documentation MCP. Use when the user asks about BILL bills, approvals or payments to explain what is possible, check the QuickBooks side of BILL-synced bills, and hand off BILL-side actions to a person.
---

# BILL accounts payable — limited support

> **Status: planned.** BILL publishes an official MCP server for its **API documentation**
> (`https://developer.bill.com/mcp`), not for reading or writing a company's live BILL data.
> This plugin only uses official MCP servers, so it does **not** read or change BILL accounts.
> When BILL ships an official live-data MCP, this skill will be upgraded.

## What you can do today

1. **Explain** the limitation in one sentence when the user asks for something in BILL.
2. **Check the QuickBooks side** of the BILL sync (BILL writes bills and bill payments into QuickBooks):
   - `company_get_context` → `company_resolve {provider: "quickbooks", external_id: realm_id}` → `company_id`;
     `skills_get {slug: "bill-ap", company_id}`; `brain_read {company_id, section: "vendors"}`.
   - Open bills: `transactions_search {types: ["Bill"], status: "open"}`; bill payments:
     `transactions_search {types: ["BillPayment"]}`.
   - Look for sync problems: duplicate bills (same vendor, amount, reference within 15 days), bill payments
     with no matching bank-feed row, bank-feed rows "BILL.COM" with no bill payment (`bank_feed_list_transactions
     {text: "BILL"}`), bills paid outside BILL left open.
3. **Hand off** BILL-side actions (approve, pay, void, vendor bank details) to a person:
   `tasks_create {company_id, assignee_type: "human", title: "BILL: <action>", description: <what and why>}`.
   Never ask for or store BILL credentials, and never paste payment details into tasks or the brain.
4. **Developers**: the BILL docs MCP can be added separately to look up BILL API endpoints while building
   an integration. It does not access company data.

## Never

- Claim to have read or changed anything in BILL.
- Use unofficial BILL connectors from this plugin.

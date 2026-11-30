---
name: link-company
description: Link a QuickBooks Online company (realm id) — and optionally a Square seller account — to a company in the Accounting Harness portal. Use when company_resolve returns not_linked, when a firm onboards a new client, or when the user says "link", "connect" or "map" a QuickBooks company to the portal.
---

# Link a company

Linking tells the portal which QuickBooks company (realm id) belongs to which client company,
so tasks, skills, AI brain, close runs and schedules all attach to the right books.
Only `admin` and `senior_accountant` keys can link.

## Steps

1. **Identify the QuickBooks company.**
   - If the user named a company: `company_directory`, then follow its result.
   - Otherwise: `company_list` (once; never in parallel with other QuickBooks Labs tools) and let the
     user pick. For an accountant firm choosing a client book, pass `client_books: true`.
   - Then `company_get_context` and `company_get_info`. Capture `realm_id`, `company_name`,
     `legal_name`, `fiscal_year_start_month`, `books_closed_through`, industry and plan.
2. **Check it is not already linked.** `company_resolve {provider: "quickbooks", external_id: realm_id}`.
   - Already linked to the intended company: say so and stop.
   - Linked to a different portal company: stop and tell the user; never relink silently.
3. **Pick the portal company.** `companies_list`. Match by name with the user. If no portal company
   exists yet, ask the user to add it in the portal (Companies → Add company) — adding a company
   changes the firm's bill, so it is a person's decision.
4. **Confirm with the user**, showing: portal company name, QuickBooks company name, realm id.
5. **Link.** `company_link {company_id, provider: "quickbooks", external_id: realm_id, external_name: company_name}`.
6. **Square (optional).** If the client sells through Square and the user wants it linked, read the
   seller's merchant/location id with the Square MCP and link it the same way with `provider: "square"`.
7. **Seed the AI brain** (with the user's OK) with an `about` entry via `brain_write`: legal name,
   industry, fiscal year start, reporting basis, books-closed date policy, who reviews the close.
   No balances.
8. **Log it.** `activity_log {company_id, action: "company_linked", summary}`.

## Then suggest

- `month-end-close` checklist review for this company.
- `bank-feed-categorize` if `bank_feed_list_connections` shows pending rows.

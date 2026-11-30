# Adding an app (ledger, payments, spend, payroll)

The harness is ledger-agnostic: the portal stores firms, companies, tasks, skills, AI brain, close runs
and schedules; each accounting system plugs in through its **official MCP server** and a set of skills.
QuickBooks Online is the first ledger; Square is the first add-on app.

## Principles

The steps below are written for a ledger. For a payments, spend or payroll app, skip the ledger
adapters: add the official server to `.mcp.json`, a provider key if companies link to it, and a skill
that reads the app and proposes entries in the ledger (see `payment-processor-to-quickbooks`).


1. **Official MCP servers only.** We do not ship scrapers or unofficial API wrappers. If a vendor has no
   official MCP for live data, the integration stays "planned" (see `skills/bill-ap`).
2. **The ledger is the source of truth.** The portal never stores balances or transaction copies; skills
   read them live.
3. **Same safety model everywhere.** Proposed entries go on the close, a person approves, then the agent posts.

## Steps

### 1. Pick a provider key

Lowercase, stable: `quickbooks`, `square`, `bill`, `xero`, `netsuite`, `sage_intacct`, …
The portal's `connections.provider` must allow it (a one-line migration in the portal repo), and
`company_link` / `company_resolve` accept it.

Decide what `external_id` is for that system — the id that never changes for a company:

| Provider | external_id |
|---|---|
| quickbooks | realm id |
| square | merchant id (or location id when locations are separate clients) |
| xero | tenant id |
| netsuite | account id |

### 2. Add the MCP server

Add an entry to `plugins/accounting-harness/.mcp.json`:

```json
"xero": {
  "type": "http",
  "url": "https://<official vendor MCP URL>"
}
```

Prefer OAuth servers (no secrets in config). If the server needs a key, read it from an environment
variable (`${XERO_API_KEY}`) and document it in the README — never commit a key.

### 3. Write the adapter section of each skill

Each core skill (month-end-close, bank-feed-categorize, bank-reconciliation, accounting-schedules,
ar-ap-review, flux-analysis) is written against QuickBooks tools today. For a new ledger, add a section
`## <Ledger>` to each skill mapping every step to that server's tools:

| Step | QuickBooks Labs | New ledger |
|---|---|---|
| Company context | `company_get_context` | … |
| Chart of accounts | `accounts_search` | … |
| Bank feed | `bank_feed_list_transactions`, `bank_feed_categorize` | … |
| Reconciliation | `reconciliation_*` | … |
| Reports | `reports_profit_and_loss`, `reports_balance_sheet`, `reports_trial_balance`, `reports_run` | … |
| Journal entry | `transactions_create` (JournalEntry) | … |
| Lock date | `books_closed_through` / `company_close_books` | … |

If a ledger cannot do a step, say so in the skill and route that step to a human task.

Keep the start sequence identical: ledger context → `company_resolve {provider, external_id}` →
`skills_get` → `brain_read`.

### 4. Add a link flow

Extend `skills/link-company` with how to find the new system's `external_id`.

### 5. Test

- Use the vendor's sandbox company.
- Run every skill read-only first; then one approved write of each kind.
- Confirm `company_resolve` works and every write appears in the portal's activity log.

### 6. Open a PR

Update the supported-apps table in the README and describe what you tested.

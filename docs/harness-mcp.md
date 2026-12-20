# Harness MCP — tool contract

The CPA Brain portal (https://cpabrain.ai) serves an MCP endpoint at `/api/mcp`
(hosted: `https://cpabrain.ai/api/mcp`)
(JSON-RPC 2.0 over streamable HTTP, stateless). The plugin connects to it as the `accounting-harness` server.

## Authentication

```
Authorization: Bearer <ACCOUNTING_HARNESS_API_KEY>
```

An API key is created in the portal (Settings → API keys). It is scoped to **one firm** and carries the
**role of the person who created it**, limited to the companies that person can access. Revoking the key
in the portal stops it immediately.

## Roles

| Role | Scope |
|---|---|
| `admin` | All companies in the firm; may link companies |
| `senior_accountant` | Assigned companies; may link companies |
| `accountant` | Assigned companies |
| `client_rep` | Their own company; client-facing tasks, close status |

A call outside the key's role or companies returns an MCP tool error with `code: "forbidden"`.

## Conventions

- Ids are UUIDs except QuickBooks ids (`account_id`, `qb_txn_id`, realm ids), which are QuickBooks strings.
- Periods are `YYYY-MM`; dates are `YYYY-MM-DD`; amounts are numbers in the company's home currency.
- `provider` is one of `quickbooks | square | bill | xero`.
- Results are returned as JSON text content and in `structuredContent`.
- Every write is recorded in the company's activity log with the key's owner and `actor_kind: "agent"`.

## Tools

### Identity and companies

| Tool | Arguments | Returns / notes |
|---|---|---|
| `whoami` | `{}` | Firm, the key owner's name and role, accessible companies |
| `companies_list` | `{}` | Companies the key can access, with their linked connections |
| `company_resolve` | `{provider, external_id}` | The portal company linked to that ledger id, or `not_linked` |
| `company_link` | `{company_id, provider, external_id, external_name?}` | Links a ledger company (e.g. QuickBooks realm id). **admin / senior_accountant only** |

### Skills

| Tool | Arguments | Returns / notes |
|---|---|---|
| `skills_list` | `{company_id?}` | Skills available, with source `company`, `firm` or `built_in` |
| `skills_get` | `{slug, company_id?}` | Skill body. Resolution: company override > firm > built-in |

### AI brain

| Tool | Arguments | Returns / notes |
|---|---|---|
| `brain_read` | `{company_id, section?, search?}` | Company entries plus firm-wide entries (`scope: firm`) |
| `brain_write` | `{company_id, section, title, body, entry_id?}` | Creates, or updates `entry_id`. `section`: `about | procedures | policies | vendors | customers | capitalisation | notes`. Source recorded as AI |

### Tasks

| Tool | Arguments | Returns / notes |
|---|---|---|
| `tasks_list` | `{company_id, status?, assignee_type?}` | `status`: `todo | in_progress | review | done | dismissed`; `assignee_type`: `agent | human | client` |
| `tasks_create` | `{company_id, title, description?, assignee_type, priority?, due_date?, period?, labels?}` | `priority`: 1 high, 2 normal, 3 low |
| `tasks_update` | `{task_id, status?, comment?}` | Comment is posted as the agent |

### Month-end close

| Tool | Arguments | Returns / notes |
|---|---|---|
| `close_start` | `{company_id, period}` | Resumes the run for the period or creates it from the company's active checklist |
| `close_read` | `{company_id, period}` | Run, items by step, entries |
| `close_update_item` | `{item_id, status, note?, evidence?}` | `status`: `open | done | skipped | blocked` |
| `close_propose_entry` | `{close_run_id, txn_date, memo, reasoning, lines: [{account_id, account_name, debit, credit, description?}], auto_reverse_on?}` | Debits must equal credits. Status `proposed` |
| `close_entries_list` | `{close_run_id, status?}` | `status`: `proposed | approved | rejected | posted` |
| `close_mark_entry_posted` | `{entry_id, qb_txn_id}` | Only for `approved` entries |
| `close_submit` | `{close_run_id, summary}` | Moves the run to `in_review`. Sign-off is human-only, in the portal |

Close steps: `reconcile`, `ap_ar`, `accruals`, `depreciation`, `statements`, `trial_balance`.

### Accounting schedules

| Tool | Arguments | Returns / notes |
|---|---|---|
| `schedules_list` | `{company_id}` | Active schedules with remaining balance |
| `schedules_read` | `{schedule_id}` | Schedule and its monthly lines |
| `schedules_create` | `{company_id, type, name, balance_account_id, balance_account_name, expense_account_id, expense_account_name, total_amount, start_period, months}` | `type`: `prepaid | accrual | deferred_revenue | depreciation | custom`. Generates straight-line lines; last line absorbs rounding |
| `schedules_mark_posted` | `{line_id, qb_txn_id}` | Marks a line posted after its entry is in QuickBooks |

### Audit

| Tool | Arguments | Returns / notes |
|---|---|---|
| `activity_log` | `{company_id, action, summary}` | Adds a line to the company's activity feed |

## Example

```bash
curl -s "$ACCOUNTING_HARNESS_URL/api/mcp" \
  -H "Authorization: Bearer $ACCOUNTING_HARNESS_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"whoami","arguments":{}}}'
```

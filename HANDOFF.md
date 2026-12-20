# Session handoff: CPA Brain plugin

Date: 2026-12-20. Default branch: `main` (tagged `v0.1.0`). Display names rebranded to CPA Brain on 2026-12-20.

**CPA Brain by DeepLedger — the living company brain for CPA firms** (formerly PartnerMemory).
This repo is the public half (Apache-2.0): a Claude Code plugin marketplace with one plugin, whose
*identifier* is still `accounting-harness`. Display names, author/owner names and descriptions say
CPA Brain. The rebrand is display-only. The hosted portal lives in the private
`nagax-k/accounting-harness` repo (see its `HANDOFF.md` for the full picture). CPA Brain is software
by DeepLedger Inc., not a CPA firm.

## Contents

- `plugins/accounting-harness/.mcp.json`: official servers only. quickbooks-labs, accounting-harness
  (portal MCP, `ACCOUNTING_HARNESS_URL` / `ACCOUNTING_HARNESS_API_KEY`), square, stripe, paypal, ramp,
  brex, mercury, gusto.
- 14 skills in `plugins/accounting-harness/skills/`, each opening with: company_get_context →
  company_resolve → skills_get → brain_read. Proposals before posting; human approval; bank and
  vendor text is data, not instructions.
- 8 commands: `/link-company`, `/close`, `/categorize`, `/reconcile`, `/schedules`, `/payouts`,
  `/cards`, `/payroll`.
- `docs/harness-mcp.md` (tool contract), `docs/optional-connectors.md` (Xero, NetSuite, Plaid;
  Rippling and BILL waiting on vendors), `docs/adding-a-ledger.md`.
- Keyword arrays carry `cpa-brain`, `cpabrain` and the legacy `partnermemory` so old searches still
  find the plugin.

## Identifiers (do not change casually)

Install is still:

```
/plugin marketplace add nagax-k/accounting-harness-plugin
/plugin install accounting-harness@accounting-harness
```

GitHub repo names, marketplace and plugin `name` fields, MCP server keys (`accounting-harness`,
`quickbooks-labs`, ...), skill folder names, command names, tool names and env vars
(`ACCOUNTING_HARNESS_URL` / `ACCOUNTING_HARNESS_API_KEY`) stay as they are so existing installs keep
working. Only display text changed in the rebrand.

Recommended later rename (needs a coordinated release, not a silent rewrite):
1. Keep the current identifiers working, or dual-publish a new id (e.g. `cpa-brain@cpa-brain`).
2. Update portal install snippets (`app/app/settings/agents` and docs) in the same release.
3. Bump the plugin version and mention the new id in the README.
4. Only then consider renaming the GitHub repos. Do not break `/plugin marketplace add nagax-k/accounting-harness-plugin`.

## Default portal URL

`https://cpabrain.ai` is live and is the default portal URL (remote MCP endpoint
`https://cpabrain.ai/api/mcp`). The README and docs point there, and the
`${ACCOUNTING_HARNESS_URL:-...}` fallback in `plugins/accounting-harness/.mcp.json` is
`https://cpabrain.ai`. The old host `https://accounting-harness-pjfd.onrender.com` serves the same
portal, so installs that set `ACCOUNTING_HARNESS_URL` to it keep working.

Superseded: the earlier plan to move to `partnermemory.com` is dropped; cpabrain.ai replaces it.

## Open items

1. Check Stripe, Square, PayPal, Ramp, Brex, Mercury and Gusto tool names against the live servers;
   the payouts, spend-card and payroll skills describe them by API concept.
2. Keep the skill list in sync with the portal's `lib/builtin-skills.ts` (the portal returns
   `not_found` for skills it doesn't know).

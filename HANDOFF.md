# Session handoff: Accounting Harness plugin

Date: 2026-11-30. Branch: `claude/accounting-harness-quickbooks-hhawa0` (the repo has no `main` yet).

**The open-source accounting harness for Claude.** This repo is the public half (Apache-2.0):
a Claude Code plugin marketplace with one plugin, `accounting-harness`. The hosted portal lives in
the private `nagax-k/accounting-harness` repo (see its `HANDOFF.md` for the full picture).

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

## Open items

1. Push to `main` (needs the owner's OK) so `/plugin marketplace add nagax-k/accounting-harness-plugin`
   installs from the default branch, then open a release.
2. Check Stripe, Square, PayPal, Ramp, Brex, Mercury and Gusto tool names against the live servers;
   the payouts, spend-card and payroll skills describe them by API concept.
3. Keep the skill list in sync with the portal's `lib/builtin-skills.ts` (the portal returns
   `not_found` for skills it doesn't know).
4. Update the default `ACCOUNTING_HARNESS_URL` when the portal gets a custom domain.

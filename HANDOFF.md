# Session handoff: PartnerMemory plugin

Date: 2026-11-30. Default branch: `main` (created from the previous Claude branch head, tagged `v0.1.0`).
The Claude working branch still exists at the same commit.

**PartnerMemory — the open-source accounting harness for Claude.** This repo is the public half
(Apache-2.0): a Claude Code plugin marketplace with one plugin, whose *identifier* is still
`accounting-harness`. Display names and descriptions say PartnerMemory. The hosted portal lives in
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

## Identifiers (do not change casually)

Install is still:

```
/plugin marketplace add nagax-k/accounting-harness-plugin
/plugin install accounting-harness@accounting-harness
```

GitHub repo names, marketplace plugin `name`, and env vars stay `accounting-harness` /
`ACCOUNTING_HARNESS_URL` / `ACCOUNTING_HARNESS_API_KEY` so existing installs keep working.

Recommended later rename (needs a coordinated release, not a silent rewrite):
1. Keep the current identifiers working, or dual-publish `partnermemory@partnermemory`.
2. Update portal install snippets (`app/app/settings/agents` and docs) in the same release.
3. Bump the plugin version and mention the new id in the README.
4. Only then consider renaming the GitHub repos. Do not break `/plugin marketplace add nagax-k/accounting-harness-plugin`.

## Default portal URL

The README default `ACCOUNTING_HARNESS_URL` is still `https://accounting-harness-pjfd.onrender.com`.
Leave it there until `partnermemory.com` actually resolves and the portal is rebuilt with
`NEXT_PUBLIC_SITE_URL=https://partnermemory.com`. Then update this default in the same change.

## Open items

1. Check Stripe, Square, PayPal, Ramp, Brex, Mercury and Gusto tool names against the live servers;
   the payouts, spend-card and payroll skills describe them by API concept.
2. Keep the skill list in sync with the portal's `lib/builtin-skills.ts` (the portal returns
   `not_found` for skills it doesn't know).
3. After DNS for `partnermemory.com` is live: update the default `ACCOUNTING_HARNESS_URL` in this
   README (see above).

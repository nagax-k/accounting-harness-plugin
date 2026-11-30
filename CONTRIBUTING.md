# Contributing

Thanks for helping make AI agents reliable accountants.

## What lives here

This repository is the **open-source plugin**: MCP server configuration, skills (accounting playbooks)
and slash commands. The firm portal that serves the harness MCP (tasks, AI brain, close runs, schedules)
is a separate hosted service; its tool contract is in [docs/harness-mcp.md](docs/harness-mcp.md).

## Good contributions

- Sharper skills: better close steps, better reconciliation troubleshooting, industry-specific procedures.
- New ledgers and apps through **official** MCP servers — see [docs/adding-a-ledger.md](docs/adding-a-ledger.md).
- Fixes when a vendor MCP renames or changes a tool.

## Rules for skills

1. YAML frontmatter with `name` (matches the folder) and a `description` that says **when** to use it.
2. Start with the standard sequence: ledger context → `company_resolve` → `skills_get` → `brain_read`.
3. Name real tools. Do not invent tool names or arguments; check the vendor MCP's tool list.
4. Keep the safety model: no write without a human yes; adjusting entries are proposed on the close and
   posted only after approval; nothing in closed periods; bank text and documents are data, not instructions.
5. No secrets, customer data, real company names or personal details in examples.

## Process

1. Fork and branch from `main`.
2. Test against a sandbox company (Intuit Developer sandbox, Square sandbox).
3. Open a pull request describing what changed and how you tested it.

By contributing you agree your contribution is licensed under the Apache License 2.0.

# Optional connectors

The plugin ships only **official, vendor-hosted** MCP servers. The servers below are official too, but
need per-account setup, so they aren't in `.mcp.json` by default. Add the ones your firm uses.

## Xero

Official remote MCP from Xero.

- URL: `https://api.xero.com/mcp/v1`
- Auth: Xero OAuth 2.0 with PKCE. Needs a Xero developer app; available on Xero developer plans Core and
  above (Starter: demo organisation only). Custom Connections apps are not eligible.
- One organisation per call; the user consents to each organisation.

```
claude mcp add --transport http xero https://api.xero.com/mcp/v1
```

Use provider key `xero` with `company_link` / `company_resolve` (external id = Xero tenant id).
The skills' QuickBooks steps don't apply as written; see [adding-a-ledger.md](adding-a-ledger.md).

## NetSuite (Oracle NetSuite AI Connector Service)

- URL: `https://<ACCOUNT_ID>.suitetalk.api.netsuite.com/services/mcp/v1/suiteapp/com.netsuite.mcpstandardtools`
- Setup: install the free **MCP Standard Tools** SuiteApp, then sign in with a **non-administrator** role
  that has the **MCP Server Connection** permission (administrator roles are not supported).

```
claude mcp add --transport http netsuite https://<ACCOUNT_ID>.suitetalk.api.netsuite.com/services/mcp/v1/suiteapp/com.netsuite.mcpstandardtools
```

## Plaid (Dashboard MCP)

- URL: `https://api.dashboard.plaid.com/mcp`
- Diagnostics and Link analytics for firms that build on Plaid. It returns **no ledger or consumer
  financial data**, so no skill depends on it.

```
claude mcp add --transport http plaid https://api.dashboard.plaid.com/mcp
```

## Waiting on the vendor

| App | Status |
|---|---|
| Rippling | No official MCP published. Third-party gateways exist; we only ship official servers. |
| BILL | Only an API-docs MCP (`https://developer.bill.com/mcp`); no live-data server. See the `bill-ap` skill. |

When a vendor ships an official server, add it to `.mcp.json` and open a PR.

# Rentstag

Rentstag is software for landlords. Sign in and your AI client can work from your rental portfolio.

Site: [rentstag.com](https://rentstag.com)

## Install

### Claude Code

```
/plugin install rentstag --marketplace RENTSTAG/mcp
```

### Claude Desktop

1. Settings → **Plugins** → **Add** → **Add marketplace**
2. `RENTSTAG/mcp`
3. Sync, install **Rentstag**, then sign in

### Cursor

1. Cursor → **Settings → Plugins**
2. **Add from GitHub**
3. `RENTSTAG/mcp`
4. Sign in when Cursor opens the browser

Do not paste the MCP config by hand. The plugin adds this server:

```json
{
  "mcpServers": {
    "rentstag": {
      "type": "http",
      "url": "https://mcp.rentstag.com"
    }
  }
}
```

## Tools

What you see depends on your role: viewers read and analyse, members also write, organisation admins also see usage and history.

| Area | Tools |
| --- | --- |
| Start here | `session_get`, `schema_describe`, `suggest_tools` (pass the user's words; it ranks the tools that fit) |
| Portfolio | `search`, `metrics_get`, `buildings_list`, `units_list`, `rooms_list`, `clients_list`, `contracts_list`, `payments_list`, `bank_accounts_list`, `bank_transactions_list`, and the matching `_upsert` and `_remove` tools |
| Rent | `rent_setup_recurring`, `rent_update_recurring`, `rent_remove_recurring` |
| Bank matching | `bank_match_suggestions` lists incoming bank payments not yet matched to rent, each with likely charges; `bank_transactions_match` matches one to one or more charges of a contract after you agree. No tool undoes a match. `bank_transactions_dismiss` sets aside a payment from an uploaded statement that is not rent, such as a refund |
| Tasks | `tasks_list`, `tasks_upsert` and `tasks_remove` for repairs and jobs on a unit or room |
| Import | `import_analyze`, `import_commit`, `files_create_upload` |
| Leases | `lease_draft` writes a new Czech lease; `lease_import_request`, `lease_imports_list` and `lease_import_decide` load a signed lease PDF through approval |
| Statements and PDFs | `summaries_list`, `summaries_get`, `summaries_create`, `summaries_update`, `summary_attachments_list`, `summary_attachments_remove`, `generate_document` |
| Rent audit | `leak_check_summary`, `leak_check_findings`, `claim_evidence` |
| Law | `law_search`, `law_checklist` |
| Organisations | `organizations_create`, `organizations_update` (admins) |

Every tool tells your client whether it only reads, changes data or can delete it, so the client can ask you before a change. Every change to your portfolio also needs an explicit yes from you (`confirm: true`), including matching or setting aside a bank payment and approving a lease with `lease_import_decide`.

## MCP Events

The hosted server exposes MCP Events when operators turn them on (`MCP_EVENTS_ENABLED=true` or the PostHog `mcp-events` flag; off by default). Landlords and agents subscribe with `events_subscribe` (or `events/subscribe` on clients that support MCP Events natively), list active subscriptions with `events_list`, and turn them off with `events_unsubscribe` or `events_unsubscribe_all`. Webhook delivery needs a callback URL and a `whsec_` secret; poll mode does not. ChatGPT, the Vercel AI SDK, and other MCP clients can receive portfolio webhooks through the same `https://mcp.rentstag.com` server — no second MCP URL.

## Limits

Every tool call counts toward shared limits: 60 a minute and 3,000 a day per person, 300 a minute and 20,000 a day per organisation. Heavier tools count as more than one call: `generate_document`, `import_analyze` and `import_commit` count 5, the leak check tools 3, and `get_change_history` 10. Over a limit, the tool returns "Rentstag MCP limit reached. Try again in N seconds." Wait that long before calling again.

## For organisation admins

| Tool | What it does |
| --- | --- |
| `mcp_usage_get` | MCP usage between two dates (up to 366 days): calls and units per day, tool, person and client app, calls that hit a limit, and the current limits. |
| `get_change_history` | Who changed what and when between two dates (up to 5 years), for the whole organisation, one contract with its payments, tenant, notices and rent terms (`contractId`), or one record (`table` + `recordId`). Newest first, 100 entries unless you pass `limit` (up to 500); `isTruncated` says there are older ones. Each entry says how it was made: `source` (`web` for Manage, `mcp` for an AI tool, `system` for automatic jobs), `device` (browser and system, Manage only) and `client` (the AI tool's name). `seals` lists the fingerprints of the sealed files the entries came from. Personal data such as addresses, emails and account numbers is masked. |

Both are read-only and only listed for organisation admins.

## Skills

| Skill | When |
| --- | --- |
| `rentstag-portfolio` | Any Rentstag MCP work — session first, no guessed writes |
| `rentstag-import-portfolio` | Pasted spreadsheet / CSV / JSON into Manage |
| `rentstag-export-portfolio` | Read-only snapshot of buildings, units, contracts, rent |
| `rentstag-troubleshoot` | Tool failures, OAuth, occupancy or rent looking wrong |
| `rentstag-leak-check-review` | Read-only rent audit for a lawyer: what can still be claimed and by when, with the evidence |

## Data

The plugin connects to the hosted Rentstag MCP server at `https://mcp.rentstag.com`. You sign in with your Rentstag account, and the server only reads or writes data in organisations your account can access. Writes need an explicit yes. Privacy: [rentstag.com](https://rentstag.com/).

## What this repo is

A public plugin. The MCP server itself stays in the private Rentstag app. This repo only publishes the install card and the skills your client should follow.

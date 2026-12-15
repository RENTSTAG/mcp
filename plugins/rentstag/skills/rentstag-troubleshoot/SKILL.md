---
name: rentstag-troubleshoot
description: Diagnose Rentstag MCP auth, permissions, and portfolio data issues. Use when tools fail, OAuth errors appear, contracts lack units, or rent looks wrong.
---

# Rentstag troubleshoot

Map symptoms to likely causes using session context and MCP tools. Fix guidance only — do not bypass auth or guess write permissions.

## Start here

1. `session_get` — or read MCP discover/initialize instructions. They are authoritative for user, organisations, roles, allowed tools, and denied tools.
2. `suggest_tools` — when the request does not name a tool. Pass the user's words unchanged. Call the highest probabilities first. Call several when several are high. Try a low probability only after the stronger tools do not answer.
3. `schema_describe` — when the issue involves invalid enums (contract state, payment status, room type, recurring period).

If a tool is denied, tell the user and stop. Do not retry with another write tool. If a tool says the MCP limit was reached, wait the stated time before calling anything again.

## Symptom map

| Symptom | Likely cause | What to check |
| --- | --- | --- |
| Occupancy / NOI / rent per m² looks invented or disagrees with the home screen | Counted units instead of the dashboard rollup | Call `metrics_get` with `metric` (`occupancy`, `noi`, `rentPerSquareMeter`, …) |
| Rent charged 12 times (monthly rent as one-off payments) | Wrong tool — should be recurring | Use `rent_setup_recurring`; never loop `payments_upsert` for monthly rent |
| Viewer cannot write | Expected — `org_viewer` has `company:content:read` only | User needs `org_member`+ for upserts and `import_commit` |
| OAuth 401 on MCP | Sign-in expired, or AuthKit resource mismatch | Sign in again. Staff: check `WORKOS_AUTHKIT_ISSUER`, `MCP_RESOURCE_URL`, `WORKOS_CLIENT_ID` exist — never print values |
| Financial statement tools fail or data looks wrong | Scope or contract id | `summaries_list`, then `summaries_get` with the `contractId`; confirm company scope |
| A write says it "requires confirm=true" | The user has not agreed to this change yet | Show what will change, get an explicit yes, then call again with `confirm: true`. This applies to every change to portfolio data, including `lease_import_decide` |
| Rent shows unpaid but the tenant paid | The bank payment is not matched to the charge yet | `bank_match_suggestions` lists unmatched incoming payments with likely charges. Show the payment and the charge, get an explicit yes, then `bank_transactions_match` with `confirm: true`. No tool undoes a match |
| A refund or a transfer between own accounts sits in the match inbox | It is not rent | Show it, get an explicit yes, then `bank_transactions_dismiss` with `confirm: true`. Only payments from an uploaded statement (`canSetAside` true); bank-feed payments stay |
| A repair or job is missing or looks stale | Task status or unit | `tasks_list` with `status` or `unitId` |
| Import rejected | Missing `confirm: true`, batch over limit, or viewer role | Max 40 buildings / 200 units per commit; member+ required |
| Invalid status / room type | Guessed enum | `schema_describe` — allowed values are listed there |
| "Rentstag MCP limit reached. Try again in N seconds." | Per-person or per-organisation limit hit; heavy tools count as several calls | Wait the stated seconds before any further call. Do not loop. An organisation admin can check usage with `mcp_usage_get` |
| Admin asks who changed a record, or how much the team uses the MCP | Admin-only tools | `get_change_history` (dates up to 5 years, optional `contractId` or `table` + `recordId`, `limit` up to 500, newest first; narrow the dates when `isTruncated` is true) and `mcp_usage_get` (dates). Only organisation admins see them |

## Security

- Never print secrets, tokens, or env values.
- The hosted server at `https://mcp.rentstag.com` uses WorkOS sign-in, not an API key.
- Do not log encrypted fields (address, email).

## Do not

- Write to Convex or Appwrite directly. Portfolio loads go through `import_analyze` / `import_commit`.
- Add a Cursor `sessionStart` MCP hook — discover/initialize instructions are the every-session channel.

## Escalation

If session shows allowed tools but calls still fail, capture: tool name, error message (redact secrets), role, organisation id.

## Checklist

- [ ] `session_get` / initialize instructions read
- [ ] Symptom matched to the table above
- [ ] `schema_describe` if enums involved
- [ ] No secrets printed

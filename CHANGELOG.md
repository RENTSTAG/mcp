# Changelog

## 1.6.0

Document six tools that ship with the hosted server release from rentstag-app PR 244: `bank_match_suggestions` (incoming bank payments not yet matched, with up to three likely charges each, the same list as the match inbox in Manage), `bank_transactions_match` (match one bank payment to one charge, or split it across up to 12 charges of one contract; needs `confirm: true` and cannot be undone), `bank_transactions_dismiss` (set aside a payment from an uploaded statement that is not rent, so it leaves the inbox; needs `confirm: true`), and `tasks_list`, `tasks_upsert` and `tasks_remove` for maintenance tasks. Skills: export lists unmatched bank payments and tasks, troubleshoot routes "rent shows unpaid but the tenant paid" to bank matching and refunds or own transfers to `bank_transactions_dismiss`, import can load tasks. Bump plugin and server card to 1.6.0.

## 1.5.0

Match the hosted server from rentstag-app (MCP clean-up). Skills no longer name three tools the hosted server stopped listing (`search_contract_financial_statement`, `get_contract_overview`, `list_contract_units`); statement questions go to `summaries_list` and `summaries_get`. Publish the `rentstag-leak-check-review` skill. Document every tool in the plugin README, the read-only and destructive hints the server now sends, and the new `confirm: true` on `lease_import_decide`. Import skill: signed lease PDFs go through `lease_import_request` and approval. `validate-plugin` checks that both manifests and `server.json` carry the same version. Bump plugin and server card to 1.5.0.

## 1.4.0

Document the shared MCP limits (per person and per organisation, heavier tools count more) and the limit message, and the two admin-only tools `mcp_usage_get` and `get_change_history`. Troubleshoot skill: wait on the limit message, route admin usage and history questions. Bump plugin and server card to 1.4.0. `get_change_history` covers up to 5 years, newest first, takes `contractId` for one contract, and says how each change was made (`source`, `device`, `client`). The tools and limits ship with the hosted server release from rentstag-app PRs 178, 182 and 192.

## 1.3.0

Document MCP Events in the root and plugin READMEs (subscribe, list, unsubscribe; client-neutral). Bump plugin and server card to 1.3.0.

## 1.2.0

Claude plugin directory readiness: `privacyPolicyUrl` in `.claude-plugin/plugin.json`, Claude manifest version aligned with Cursor and `server.json`, one-step Claude Code install line, client-neutral plugin README with a privacy link to rentstag.com and data note.

## 1.1.0

Sync plugin content from `rentstag-app` `dev` (`apps/mcp/cursor-plugin`): landlord README and install copy, square logo assets, `suggest_tools` guidance in the troubleshoot skill, import skill wording aligned with the monorepo, plugin description and version 1.1.0. Hosted MCP changes since September (JSON Schema tool inputs, tool ranking, MCP 2026 client metadata) ship from the monorepo deployment at `https://mcp.rentstag.com`; this release updates the public install card and skills only.

## 1.0.0

Plugin for Cursor, Claude, and ChatGPT. Hosted MCP plus portfolio skills.

# Rentstag

Rentstag is software for landlords. Sign in from your client and work from your rental portfolio.

<details>
<summary>Cursor</summary>

1. Settings → **Plugins**
2. **Add from GitHub**
3. `RENTSTAG/mcp`
4. Install **Rentstag**, then sign in

</details>

<details>
<summary>Claude Desktop</summary>

Use Desktop, not Claude.ai.

1. Settings → **Plugins** → **Add** → **Add marketplace**
2. `RENTSTAG/mcp`
3. Sync, install **Rentstag**, then sign in

</details>

<details>
<summary>Claude Code</summary>

```
/plugin install rentstag --marketplace RENTSTAG/mcp
```

On older versions:

```
claude plugin marketplace add RENTSTAG/mcp
claude plugin install rentstag
```

Then sign in.

</details>

<details>
<summary>Claude.ai</summary>

Settings → Connectors → add `https://mcp.rentstag.com`.

Then upload each folder in [`plugins/rentstag/skills`](plugins/rentstag/skills) (or attach the `SKILL.md` files as project instructions). The URL alone is incomplete.

</details>

<details>
<summary>ChatGPT</summary>

1. Developer Mode → MCP → `https://mcp.rentstag.com` → sign in
2. Plugins → Skills → upload each folder in [`plugins/rentstag/skills`](plugins/rentstag/skills)

The URL alone is incomplete.

</details>

<details>
<summary>Other clients</summary>

Streamable HTTP at `https://mcp.rentstag.com` plus every folder in [`plugins/rentstag/skills`](plugins/rentstag/skills). Server card: [`server.json`](./server.json). The URL alone is incomplete.

</details>

## What you can ask

Occupancy, buildings, units, contracts, and rent in the signed-in organisation. Import a pasted spreadsheet or a signed lease PDF, write a new Czech lease, export a read-only portfolio snapshot, run a rent audit of what can still be claimed, and look up rent law. Use `suggest_tools` when you are not sure which tool fits (see the troubleshoot skill). The full tool list is in the [plugin README](plugins/rentstag/README.md#tools).

Writes need an explicit yes. Viewers can read and analyse; members can commit.

## MCP Events

When operators enable MCP Events on the hosted server (`MCP_EVENTS_ENABLED=true` or the PostHog `mcp-events` flag; off by default), signed-in users turn portfolio events on with `events_subscribe` or `events/subscribe`, list them with `events_list`, and turn them off with `events_unsubscribe` or `events_unsubscribe_all`. ChatGPT, the Vercel AI SDK, and other MCP clients can subscribe to portfolio webhooks (for example payment events) at `https://mcp.rentstag.com` — the same URL as the rest of the server.

## Privacy

[rentstag.com](https://rentstag.com/)

## License

MIT

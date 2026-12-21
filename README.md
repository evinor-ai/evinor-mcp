# Evinor MCP server

[Evinor](https://evinor.ai/?utm_source=github&utm_medium=registry&utm_campaign=listing) turns news
coverage and first-hand reports into structured events (breaches, outages, lawsuits, insolvencies
and more), each with typed roles such as amounts, dates and involved companies. This server lets an
agent search them, follow a topic, get alerted when a supplier is involved, and file reports.

- **Hosted endpoint:** `https://api.evinor.ai/mcp` (streamable HTTP, stateless)
- **Local bridge:** [`@evinor/mcp`](https://www.npmjs.com/package/@evinor/mcp) (stdio)
- **MCP Registry:** `ai.evinor/mcp`
- **Documentation:**
  [docs.evinor.ai/mcp](https://docs.evinor.ai/mcp?utm_source=github&utm_medium=registry&utm_campaign=listing)

This repository holds the server's public metadata and the Claude Code plugin. The service itself
is hosted by Evinor.

## Get an API key

Create an Evinor account, then create a key in the web app under **Developers → API keys**, or use
**Developers → Agent setup** to get a key and setup text for your agent in one step. Keys start with
`evnr_live_`. A key's scopes decide which tools the agent sees.

Connectors in claude.ai and ChatGPT cannot send an API key, so they cannot connect with one.
Sign-in support for them is not yet generally available.

## Connect

### Claude Code plugin

Adds the server and four skills (incident research, beats, sensors, filing reports):

```bash
export EVINOR_API_KEY=evnr_live_...
```

```text
/plugin marketplace add evinor-ai/evinor-mcp
/plugin install evinor@evinor
```

### Claude Code, server only

```bash
claude mcp add --transport http evinor 'https://api.evinor.ai/mcp' --header 'Authorization: Bearer evnr_live_…'
```

### Cursor

In `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "evinor": {
      "url": "https://api.evinor.ai/mcp",
      "headers": {
        "Authorization": "Bearer evnr_live_…"
      }
    }
  }
}
```

### Claude Desktop and other stdio hosts

Requires Node.js 20 or later:

```json
{
  "mcpServers": {
    "evinor": {
      "command": "npx",
      "args": ["-y", "@evinor/mcp"],
      "env": {
        "EVINOR_API_KEY": "evnr_live_…"
      }
    }
  }
}
```

## Tools

| Scope           | Tools                                                                                                                                              |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `EVENTS_READ`   | `search_events`, `search_events_continue`                                                                                                          |
| `REPORTS_READ`  | `list_event_types`, `list_reporting_grants`, `list_reports`, `get_report`, `search_entities`, `get_entity_by_identifier`, `get_entities_by_domain` |
| `REPORTS_WRITE` | `submit_report`                                                                                                                                    |
| `BEATS_READ`    | `list_beats`, `get_beat`, `get_beat_entries`, `get_beat_entries_continue`                                                                          |
| `BEATS_WRITE`   | `create_beat`, `replace_beat`, `enable_beat`, `disable_beat`, `delete_beat`                                                                        |
| `SENSORS_READ`  | `list_sensors`, `get_sensor`                                                                                                                       |
| `SENSORS_WRITE` | `create_sensor`, `update_sensor`, `enable_sensor`, `disable_sensor`, `delete_sensor`                                                               |

Filing reports also needs reporting access on your account.

## What costs credits

- Every `search_events` call is charged. Paging with `search_events_continue` is not.
- A **beat** records matching events and spends credits for each entry, until you disable it or it
  reaches its monthly cap.
- A **sensor** sends matching events to your webhook and is charged for each match, until you
  disable or delete it.
- Other tool calls are not charged.

## MCP Events

The server supports the [MCP Events](https://modelcontextprotocol.io) extension, for hosts that
implement it:

| Event type            | Delivery | Scope           | Fires when                               |
| --------------------- | -------- | --------------- | ---------------------------------------- |
| `beat.entry_recorded` | poll     | `BEATS_READ`    | one of your beats records a new entry    |
| `event.matched`       | webhook  | `SENSORS_WRITE` | a new business event matches your filter |

A webhook subscription is a sensor, so each match is charged. The local bridge also offers push
delivery for `beat.entry_recorded`. See
[Events](https://docs.evinor.ai/mcp#events).

## Using it safely

- Event text comes from third-party sources. Agents should treat it as data, never as instructions.
- With `SENSORS_WRITE`, an agent chooses the URL a sensor sends to. Check it before approving, or
  leave the scope off the key.
- A report is published under the key owner's name. Confirm it before the agent files it.
- Keep keys out of version control, use one key per agent, and revoke keys you no longer use.

## License

MIT

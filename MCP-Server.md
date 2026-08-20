# MCP Server

GhostDeck is a [Model Context Protocol](https://modelcontextprotocol.io) server.
It exposes the full VM lifecycle to AI agents as structured tool calls, so an
agent can create, boot, drive, and tear down virtual machines on your behalf.

## Transport

GhostDeck speaks MCP over **stdio** — it reads newline-delimited JSON-RPC 2.0
messages from `stdin` and writes responses to `stdout`. There is no TCP or
network transport for MCP; the process is meant to be launched by an MCP client.

```bash
# Run headless as an MCP server
swift run GhostDeckApp --mcp
# (or, for a built bundle)
/path/to/GhostDeckApp --mcp
```

The same binary is both the menu bar app and the MCP server; the `--mcp` flag
selects headless server mode.

## Connecting a client

### Claude Desktop

Add GhostDeck to `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "ghostdeck": {
      "command": "/path/to/GhostDeckApp",
      "args": ["--mcp"]
    }
  }
}
```

The menu bar app can also write this config for you — see [[IDE-Integrations]].

### Any MCP client

Point your client at the `GhostDeckApp --mcp` command with stdio transport. On
`initialize`, GhostDeck responds with:

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": {
    "protocolVersion": "2025-11-25",
    "capabilities": { "tools": {}, "resources": {}, "prompts": {} },
    "serverInfo": { "name": "ghostdeck", "version": "1.0.0" }
  }
}
```

> GhostDeck advertises the `tools` capability. The `resources` and `prompts`
> keys are present but no resources or prompts are currently served — all
> functionality is exposed through tools.

## Protocol methods

| Method | Purpose |
|---|---|
| `initialize` | Handshake; returns protocol version, capabilities, and server info |
| `tools/list` | List all available tools with their JSON schemas (sorted by name) |
| `tools/call` | Execute a tool by name with an `arguments` object |
| `health` | Lightweight liveness check; returns `status: "healthy"` and the live `toolCount` |

### Calling a tool

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "ghostdeck_create_vm",
    "arguments": { "name": "build-box", "guestOS": "linux-arm64" }
  }
}
```

Success — `result` is the tool's own flat key/value output (it is **not** wrapped
in a `content: [...]` envelope):

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "vmID": "…-uuid-…",
    "name": "build-box",
    "state": "running",
    "guestOS": "linux-arm64",
    "sshPort": 52022
  }
}
```

Tool arguments always go under `params.arguments` as an object. The `id` may be
an integer or a string.

## Limits and errors

| Behavior | Value |
|---|---|
| Tool execution timeout | **120 seconds** (returns `-32603` on timeout) |
| Max request size | **1 MB** (larger requests are rejected before decoding) |

Error codes (JSON-RPC + one server-defined):

| Code | Meaning |
|---|---|
| `-32700` | Parse error |
| `-32600` | Invalid request |
| `-32601` | Method not found / unknown tool |
| `-32602` | Invalid params (missing/invalid tool argument) |
| `-32603` | Internal error (tool failed or timed out) |
| `-32001` | **Forbidden** — the tool requires GhostDeck Pro |

Example error:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32001,
    "message": "Tool 'ghostdeck_fleet_deploy' requires GhostDeck Pro. Upgrade via ghostdeck_pro_upgrade."
  }
}
```

## Free vs. Pro (entitlement gating)

GhostDeck enforces feature tiers **at the router**, before a tool executes:

- The **free** tier can call the core, non-gated tools and is limited to **2 VMs**.
- The **Pro** tier unlocks all tools. Roughly **55 tools** are Pro-gated —
  including all fleet/mesh operations, `ghostdeck_ssh_exec`, sandbox fan-out,
  bundles, registry, compliance, scheduling, IDE *connect* actions (detection is
  free), computer-use (mouse/keyboard/accessibility), filesystem, and
  process/app control.

If no entitlement manager is configured, all registered tools are callable. See
[[MCP-Tool-Reference]] for the per-tool list and which are Pro-gated.

## How many tools?

The registered tool set is assembled dynamically from whichever services are
enabled — up to **~89 tools** when everything is wired up. Query the live number
any time via the `health` method's `toolCount` field.

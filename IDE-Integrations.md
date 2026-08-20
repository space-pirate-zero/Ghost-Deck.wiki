# IDE Integrations

GhostDeck can detect and connect AI coding tools and IDEs to your VMs, and can
register itself as an MCP server in their configs. The Integrations tab in
Settings auto-detects installed tools.

## Supported tools

| Tool | Bundle ID | Detect | Connect |
|---|---|---|---|
| Claude Code / Claude Desktop | `com.anthropic.claudedesktop` | `ghostdeck_detect_claude` | `ghostdeck_connect_claude` 🔒 |
| ChatGPT / OpenAI Codex | `com.openai.chat` | `ghostdeck_detect_openai` | `ghostdeck_connect_openai` 🔒 |
| Xcode | `com.apple.dt.Xcode` | `ghostdeck_detect_xcode` | `ghostdeck_connect_xcode` 🔒 |
| VS Code | `com.microsoft.VSCode` | `ghostdeck_detect_vscode` | `ghostdeck_connect_vscode` 🔒 |

Detection is available on the free tier; connecting is Pro-gated (🔒). See
[[MCP-Tool-Reference#ide-integration-8]].

## Registering GhostDeck as an MCP server

From **Settings → Integrations**, GhostDeck can write the MCP server entry into a
detected tool's config for you:

- **Claude Desktop** — `~/Library/Application Support/Claude/claude_desktop_config.json`
- **VS Code** — `.vscode/settings.json`

The entry it writes matches the manual configuration:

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

See [[MCP-Server]] for the full connection reference.

## Running Claude Code inside a VM

`ghostdeck_run_claude_code` installs and runs the Claude Code CLI *inside* a VM,
so an agent can operate on a project in an isolated guest. Pair it with
`ghostdeck_mount_directory` (to share the project) and `ghostdeck_connect_claude`
(to wire the workspace).

# GhostDeck Wiki

**GhostDeck** is a native macOS menu bar application that provides full-lifecycle
management of macOS and Linux virtual machines through Apple's Virtualization
framework. It operates as a **Model Context Protocol (MCP) server**, exposing the
entire VM lifecycle to Claude and other MCP-compatible clients as structured tool
calls, and forms a **Bonjour mesh network** across host machines for fleet-wide
orchestration.

> Isolate heavyweight host security tooling (CrowdStrike, Jamf, SentinelOne) while
> doing development work inside clean, unencumbered VMs — piped to your host with
> clipboard sync, SSH management, and full AI-agent control over MCP.

## Start here

| If you want to… | Go to |
|---|---|
| Install GhostDeck | [[Installation]] |
| Get a first VM running | [[Getting-Started]] |
| Drive VMs from an AI agent | [[MCP-Server]] |
| Look up a specific tool | [[MCP-Tool-Reference]] |
| Understand VM concepts | [[VM-Management]] |
| Run a multi-machine fleet | [[Networking-and-Fleet-Mesh]] |
| Connect an IDE | [[IDE-Integrations]] |
| Understand the security model | [[Security-Model]] |
| Build from source / contribute | [[Development]] · [[Contributing]] |

## At a glance

- **Platform:** macOS 15+ (Sequoia), Apple Silicon recommended
- **Language:** Swift 6.0, strict concurrency, actor-based services
- **Interface:** menu bar app **and** headless MCP server (`--mcp`)
- **MCP tools:** 89 tools across 15+ categories — see [[MCP-Tool-Reference]]
- **Fleet:** zero-config Bonjour discovery across hosts on the same Apple ID
- **Tests:** 3,727 tests across 213 files
- **License:** MIT

## How the pieces fit

```
┌─────────────────┐     MCP (stdio)      ┌──────────────────────┐
│  AI agent / IDE │ ───────────────────▶ │  GhostDeck MCP server │
│ (Claude, etc.)  │   tools/call         │  (menu bar or --mcp)  │
└─────────────────┘                      └──────────┬───────────┘
                                                    │ Virtualization.framework
                                          ┌─────────▼─────────┐
                                          │   macOS / Linux   │
                                          │       VMs         │
                                          └─────────┬─────────┘
                                                    │ Bonjour mesh (_ghostdeck._tcp)
                                          ┌─────────▼─────────┐
                                          │  Other GhostDeck  │
                                          │   hosts (fleet)   │
                                          └───────────────────┘
```

See [[Architecture]] for the full picture.

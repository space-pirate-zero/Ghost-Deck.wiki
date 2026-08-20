# Architecture

GhostDeck is split into a pure-logic core library and a thin SwiftUI app, with
every capability surfaced through MCP. This page explains how the pieces fit.

## Package layout

```
Sources/
├── GhostDeckCore/          # pure logic, no UI — fully testable
│   ├── Models/             # GhostMachine, VMState, GuestOS, NetworkMode, …
│   ├── Services/           # VMEngine, FleetManager, SSHExecutor, BundleManager, …
│   ├── Security/           # ObfuscatedString, RuntimeGuard
│   ├── Config/             # Defaults, SandboxPaths
│   └── MCP/                # MCPRouter, MCPStdioServer, MCPToolRegistry, Tools/
└── GhostDeckApp/           # macOS menu bar app (SwiftUI)
    ├── MenuBar/            # menu content, VM tiles, fleet section
    ├── Views/              # toolbox, quick launch, welcome, settings
    └── Design/             # cel-shading, animation tokens, effects
```

The two build products are `GhostDeckCore` (a library, links
`Virtualization.framework`) and `GhostDeckApp` (the executable). Tests target the
core.

## Design principles

- **Actor-based concurrency.** Services are Swift `actor`s behind protocols
  (`VMEngineProtocol`, `CommandExecutor`, …) so they're safe under Swift 6 strict
  concurrency and easy to mock in tests. The build uses Swift 6 language mode.
- **MCP-first.** Every VM operation is an MCP tool. The menu bar UI and AI agents
  go through the same tool surface, so there's a single source of truth for
  behavior.
- **Main-actor VZ boundary.** Apple's `VZVirtualMachine` objects are non-Sendable
  and must be driven on the main actor. `VZInstanceRegistry` (`@MainActor`) owns
  every live VM and bridges VZ's completion-handler APIs; the `VMEngine` actor
  holds metadata and delegates the actual start/stop/save/restore to the registry.

## Two entry points, one binary

The same executable runs as either the menu bar app or a headless MCP server:

```
GhostDeckApp            → SwiftUI menu bar app (LSUIElement, no Dock icon)
GhostDeckApp --mcp      → headless MCP server over stdio
```

In `--mcp` mode the app builds a headless service container, wires an
`MCPStdioServer` around an `MCPRouter`, registers tools, starts the mesh, and runs
the event loop.

## Request flow (MCP)

```
client ──(JSON-RPC over stdio)──▶ MCPStdioServer
                                      │ decode, size-check (≤1 MB)
                                      ▼
                                  MCPRouter.handle
                                      │ initialize | tools/list | tools/call | health
                                      │ entitlement check (Pro gating)
                                      │ 120 s timeout
                                      ▼
                                  MCPTool.execute ──▶ Services (actors)
                                      │                    │
                                      ▼                    ▼
                                  MCPResult          VZInstanceRegistry / VMEngine
```

Tools are registered dynamically from whichever services the container provides,
so the live tool count (~89 when fully wired) is reported by the `health` method.
See [[MCP-Server]] for the protocol details.

## Key services

| Service | Responsibility |
|---|---|
| `VMEngine` (actor) | VM lifecycle, metadata, SSH port allocation, disk creation |
| `VZInstanceRegistry` (@MainActor) | owns/operates live `VZVirtualMachine`s |
| `FleetManager` (actor) | Bonjour fleet state, host discovery, remote VM ops |
| `SSHExecutor` / `TerminalSessionManager` | hardened SSH + tmux sessions |
| `BundleManager` | encrypted, integrity-checked VM bundles |
| `CheckpointManager` / `TimeTravelService` | forking, checkpoints, timeline |
| `SandboxManager` / `AISandboxService` | ephemeral sandboxes, AI-suggested configs |
| `ProvisioningEngine` | tool-card installation with dependency resolution |

## Fleet mesh

Hosts advertise `_ghostdeck._tcp` over Bonjour, authenticate with TLS-PSK, and
exchange expiring signed commands. Details and the security model are in
[[Networking-and-Fleet-Mesh]] and [[Security-Model]].

## Testing

3,727 tests across 213 files, all on the Swift Testing framework, split into
unit / E2E / UI targets. See [[Testing]].

# FAQ

### What is GhostDeck?

A native macOS menu bar app for full-lifecycle management of macOS and Linux VMs
via Apple's Virtualization framework. It doubles as an MCP server so AI agents can
create and drive VMs, and it links hosts into a Bonjour fleet. See [[Home]].

### What do I need to run it?

macOS 15+ (Sequoia), Apple Silicon recommended, and Swift 6.0+ to build from
source. See [[Installation]].

### Do I need an Apple Developer account?

No — `swift build` / `swift run` work without one. You only need a Team ID to
produce a **signed** app bundle for distribution. The repo hardcodes no team; set
your own via `DEVELOPMENT_TEAM`. See [[Development]].

### Can it run Windows / x86 Linux?

It runs macOS and ARM64 Linux guests natively, plus x86 Linux via Rosetta.
Windows guests are not a supported guest OS. See [[VM-Management]].

### How do I connect it to an AI agent?

Run `GhostDeckApp --mcp` and register it as an MCP server (stdio transport). For
Claude Desktop, add it to `claude_desktop_config.json` — the menu bar app can
write that for you. See [[MCP-Server]] and [[IDE-Integrations]].

### What's the difference between the free and Pro tiers?

The free tier runs the core tools and is limited to 2 VMs. Pro unlocks all tools
(fleet/mesh, SSH exec, computer-use, filesystem, bundles, and more) and removes
the VM limit. Gating is enforced at the MCP router. See [[MCP-Server]].

### Is the fleet mesh secure?

Yes — hosts authenticate with a TLS-PSK handshake derived from a mesh secret that
is never broadcast, and destructive remote actions (destroy/transfer) are
disabled by default. See [[Networking-and-Fleet-Mesh]] and [[Security-Model]].

### Will it leak my clipboard secrets into a VM?

The clipboard bridge filters sensitive content in both directions (API keys,
private keys, tokens, card numbers, and more) and drops the transfer if it
matches. See [[Security-Model]].

### Where does GhostDeck store VMs?

Under its Application Support directory (`…/GhostDeck/VMs/<uuid>/`). Full layout in
[[Configuration-Reference#on-disk-layout]].

### How many MCP tools are there?

Up to ~89, assembled from whichever services are enabled. Query the live count via
the `health` method. See [[MCP-Tool-Reference]].

### How do I report a security issue?

Privately, via GitHub's private vulnerability reporting — see
[SECURITY.md](https://github.com/space-pirate-zero/Ghost-Deck/blob/main/SECURITY.md), not a
public issue.

### How can I contribute?

Read [[Contributing]], run `make ci`, and open a PR. Discuss large changes in an
issue first.

# Configuration Reference

This page documents GhostDeck's default constants, on-disk layout, and the
environment variables used for signing/release. Defaults live in
`GhostDeckDefaults` (`Sources/GhostDeckCore/Config/Defaults.swift`).

## VM defaults & limits

| Setting | Default | Range |
|---|---|---|
| CPU cores | 4 | 1–16 |
| Memory | 8 GB | 4–128 GB |
| Disk | 64 GB | 16–2048 GB |
| Network mode | NAT | — |
| macOS VMs per host | — | max 2 |
| Free-tier VM limit | — | 2 |

## SSH

| Setting | Value |
|---|---|
| Host port range | 2200–2299 |
| Default username | `ghostdeck` |
| Key type | Ed25519 (private key `chmod 600`) |
| SSH options | `StrictHostKeyChecking=yes`, per-VM `known_hosts`, `ConnectTimeout=10` |

## Mesh / fleet

| Setting | Value |
|---|---|
| Bonjour service type | `_ghostdeck._tcp` |
| Heartbeat interval | 5.0 s |
| Missed-heartbeat threshold | 3 |
| Max mesh connections | 50 |
| Max framed message | 1 MiB |
| Remote destructive actions | disabled by default (`ghostdeck.mesh.allowRemoteDestructiveActions`) |

See [[Networking-and-Fleet-Mesh]].

## MCP

| Setting | Value |
|---|---|
| Protocol version | `2025-11-25` |
| Server name / version | `ghostdeck` / `1.0.0` |
| Tool timeout | 120 s |
| Max request size | 1 MB |

## Display

| Setting | Value |
|---|---|
| Default resolution | 1920×1200 |
| Pixel density | 144 PPI |
| Default / max stream FPS | 30 / 60 |

## Sandbox

| Setting | Value |
|---|---|
| Sandbox CPU / memory | 2 cores / 4 GB |
| Default / max timeout | 300 s / 3600 s |
| VM name prefix | `sandbox-` |
| Fan-out max VMs | 16 |

## File sync

- **Ignore patterns:** `.git`, `node_modules`, `build/`, `.DS_Store`, `*.swp`, `.ghostconflict`
- **Conflict extension:** `.ghostconflict`

## Port forwarding

| Setting | Value |
|---|---|
| Max rules | 32 |
| Host port range | 10000–65535 |
| Auto-detect ports | 80, 443, 3000, 5173, 8080, 8443 |

## Other limits

| Feature | Limit |
|---|---|
| Workspace recipe VMs | 8 |
| Scheduling rules per VM | 20 |
| Checkpoints per VM | 100 |
| Computer-use file read | 1 MB |
| Computer-use type text | 10,000 chars |
| Accessibility tree depth | default 5, max 20 |
| Bundle extension | `.ghostbundle` |

## IDE bundle identifiers

Used to detect installed tools on the host/guest (see [[IDE-Integrations]]):

| IDE | Bundle ID | Config path |
|---|---|---|
| Claude Desktop | `com.anthropic.claudedesktop` | `Library/Application Support/Claude/claude_desktop_config.json` |
| ChatGPT | `com.openai.chat` | — |
| Xcode | `com.apple.dt.Xcode` | — |
| VS Code | `com.microsoft.VSCode` | `.vscode/settings.json` |

## On-disk layout

GhostDeck stores everything under an Application Support root. When sandboxed
(the shipping app), that is:

```
~/Library/Containers/com.ghostdeck.app/Data/Library/Application Support/GhostDeck/
```

(Non-sandboxed builds use `~/Library/Application Support/GhostDeck/`.) Layout:

```
GhostDeck/
├── VMs/            # per-VM dirs: <uuid>/config.json, disk.img, snapshots/
├── Bundles/        # exported .ghostbundle files
├── Recipes/        # multi-VM workspace recipes
├── Shared/         # VirtioFS shared directories
├── Baselines/      # visual-regression baselines
├── Toolbox/Custom/ # custom .ghostcard tool cards
├── Config/         # fleet configuration
└── ssh/            # per-VM keys + known_hosts + control sockets
```

## Release / signing environment variables

The repo hardcodes no credentials. Signed builds read everything from the
environment (see the `Makefile` and [[Development]]):

| Variable | Purpose |
|---|---|
| `DEVELOPMENT_TEAM` / `TEAM_ID` | your Apple Developer Team ID |
| `ASC_KEY_ID` | App Store Connect API key ID |
| `ASC_ISSUER_ID` | App Store Connect issuer ID |
| `ASC_KEY_FILE` | path to your AuthKey `.p8` |

Never commit `.p8` keys, certificates, or `.env` files — `.gitignore` blocks
them and `make ci` runs a secrets scanner that fails closed.

# Getting Started

This walkthrough takes you from a fresh install to a running VM you can drive
from an AI agent. If you haven't installed yet, see [[Installation]].

## 1. Launch GhostDeck

```bash
swift run GhostDeckApp
```

The ghost/pirate glyph appears in your menu bar. Click it to open the fleet panel.

## 2. Create your first VM

You can create a VM two ways — from the menu bar UI, or via an MCP tool call.

**From the UI:** open the menu bar panel → **New VM** → choose an OS (macOS or
Linux), CPU count, memory, and disk size → **Create**.

**Over MCP:** call `ghostdeck_create_vm` with a config. See [[VM-Management]] for
every field, and [[MCP-Tool-Reference#vm-lifecycle-10]] for the tool contract.

## 3. Start it and watch it boot

- UI: select the VM tile → **Start**. The display streams into the host.
- MCP: `ghostdeck_start_vm` → `ghostdeck_capture_screen` to grab a frame, or
  `ghostdeck_start_display_stream` for live HEVC/H.264.

## 4. Work inside the VM

Once booted, you have the full toolset:

| Want to… | Use |
|---|---|
| Run a command | `ghostdeck_ssh_exec` |
| Read/write files | `ghostdeck_fs_read` / `ghostdeck_fs_write` |
| Type / click | `ghostdeck_type_text`, `ghostdeck_mouse_click` |
| Share a host folder | `ghostdeck_mount_directory` (VirtioFS) |
| Sync the clipboard | `ghostdeck_clipboard_sync` (with content filtering) |

## 5. Drive it from an AI agent

Connect GhostDeck as an MCP server to your agent of choice and let it orchestrate
VMs directly. Full setup — including the Claude Desktop config block — is in
[[MCP-Server]].

## 6. Snapshot before you experiment

```
ghostdeck_snapshot_vm   → point-in-time snapshot
ghostdeck_revert_vm     → roll back to a named snapshot
ghostdeck_fork_vm       → branch a running VM into an independent copy
ghostdeck_checkpoint    → checkpoint for instant rollback
```

## Next steps

- **Scale out:** add more hosts and orchestrate them as one fleet → [[Networking-and-Fleet-Mesh]]
- **Automate:** browse every capability → [[MCP-Tool-Reference]]
- **Tune:** ports, paths, and defaults → [[Configuration-Reference]]
- **Troubleshoot:** see [[Troubleshooting]] and the [[FAQ]]

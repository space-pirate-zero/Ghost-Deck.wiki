# MCP Tool Reference

Every GhostDeck capability is an MCP tool, namespaced with the `ghostdeck_`
prefix. This page lists all tools by category. See [[MCP-Server]] for the
request/response format, error codes, and how to connect a client.

**Conventions**
- 🔒 = **Pro-gated** (rejected with error `-32001` on the free tier). Roughly 55
  of the tools are Pro-gated; the rest are available on the free tier (which is
  also limited to 2 VMs).
- Results are returned as the tool's own flat JSON object under `result` (no
  `content: [...]` envelope).
- The exact set is assembled from enabled services — up to **~89 tools**. Call
  the `health` method for the live `toolCount`.

---

## VM Lifecycle (10)

| Tool | Description |
|------|-------------|
| `ghostdeck_create_vm` | Create a new VM with OS, CPU, memory, disk config |
| `ghostdeck_start_vm` | Start a stopped VM |
| `ghostdeck_stop_vm` | Stop a running VM |
| `ghostdeck_list_vms` | List VMs with optional state filter |
| `ghostdeck_destroy_vm` | Permanently delete a VM (requires `confirm`) |
| `ghostdeck_snapshot_vm` | Create a point-in-time snapshot |
| `ghostdeck_revert_vm` | Revert to a named snapshot |
| `ghostdeck_configure_vm` | Partial update of VM settings (CPU, memory, disk, network) |
| `ghostdeck_mount_directory` | Mount a host directory into a VM via VirtioFS |
| `ghostdeck_list_mounts` | List shared filesystem mounts for a VM |

See [[VM-Management]] for the VM model, states, and limits.

## Fleet Mesh (9) 🔒

| Tool | Description |
|------|-------------|
| `ghostdeck_fleet_status` | Get all fleet hosts with resource stats |
| `ghostdeck_fleet_host_detail` | Detailed info for a specific host |
| `ghostdeck_fleet_remote_start` | Start a VM on a remote host |
| `ghostdeck_fleet_remote_stop` | Stop a VM on a remote host |
| `ghostdeck_fleet_remote_pause` | Pause a VM on a remote host |
| `ghostdeck_fleet_remote_list` | List VMs on a remote host |
| `ghostdeck_fleet_deploy` | AI-selected deployment to the optimal fleet host |
| `ghostdeck_sync_config` | Push profiles to fleet peers |
| `ghostdeck_apply_profile` | Apply an environment profile to a VM |

See [[Networking-and-Fleet-Mesh]].

## Display (3)

| Tool | Description |
|------|-------------|
| `ghostdeck_capture_screen` | Capture VM display as base64 PNG |
| `ghostdeck_start_display_stream` | Start HEVC/H.264 display streaming |
| `ghostdeck_stop_display_stream` | Stop an active display stream |

## Keyboard & Mouse (6) 🔒

| Tool | Description |
|------|-------------|
| `ghostdeck_send_keystrokes` | Send keyboard input to a VM |
| `ghostdeck_type_text` | Type a text string into a VM (max 10,000 chars) |
| `ghostdeck_mouse_move` | Move mouse cursor to coordinates |
| `ghostdeck_mouse_click` | Click at coordinates with button options |
| `ghostdeck_mouse_drag` | Drag from one position to another |
| `ghostdeck_mouse_scroll` | Scroll at coordinates |

## Accessibility (3) 🔒

| Tool | Description |
|------|-------------|
| `ghostdeck_read_accessibility_tree` | Read the accessibility tree of a VM window (max depth 20, default 5) |
| `ghostdeck_find_element` | Find UI elements by accessibility attributes |
| `ghostdeck_click_element` | Click a UI element by accessibility reference |

## File System (6) 🔒

| Tool | Description |
|------|-------------|
| `ghostdeck_fs_read` | Read a file inside a VM (max 1 MB) |
| `ghostdeck_fs_write` | Write a file inside a VM |
| `ghostdeck_fs_list` | List directory contents in a VM |
| `ghostdeck_fs_delete` | Delete a file or directory in a VM |
| `ghostdeck_fs_mkdir` | Create a directory in a VM |
| `ghostdeck_fs_stat` | Get file metadata in a VM |

## Process Management (3) 🔒

| Tool | Description |
|------|-------------|
| `ghostdeck_process_list` | List running processes in a VM |
| `ghostdeck_process_kill` | Kill a process in a VM |
| `ghostdeck_process_info` | Get detailed info on a process |

## App Control (3) 🔒

| Tool | Description |
|------|-------------|
| `ghostdeck_app_launch` | Launch an application in a VM |
| `ghostdeck_app_quit` | Quit an application in a VM |
| `ghostdeck_app_list` | List running applications in a VM |

## Dev Toolbox (4)

| Tool | Description |
|------|-------------|
| `ghostdeck_toolbox_list` | Browse tool cards with category/platform filters |
| `ghostdeck_toolbox_install` 🔒 | Install tool cards on a VM via the provisioning engine |
| `ghostdeck_toolbox_status` | Get the installed toolset for a VM |
| `ghostdeck_create_custom_card` | Create a custom `.ghostcard` tool card |

## SSH & Terminal (6)

| Tool | Description |
|------|-------------|
| `ghostdeck_ssh_exec` 🔒 | Execute a command in a VM via SSH |
| `ghostdeck_rotate_ssh_key` | Rotate SSH keys for a VM |
| `ghostdeck_list_ssh_keys` | List SSH key pairs |
| `ghostdeck_terminal_create` | Create a tmux session inside a VM |
| `ghostdeck_terminal_list` | List tmux sessions for a VM |
| `ghostdeck_terminal_kill` | Kill a tmux session |

## Clipboard (3)

| Tool | Description |
|------|-------------|
| `ghostdeck_clipboard_copy` | Copy content to VM clipboard (with content filtering) |
| `ghostdeck_clipboard_paste` | Paste from VM clipboard |
| `ghostdeck_clipboard_sync` | Start/stop bidirectional clipboard sync |

Clipboard content is filtered for secrets — see [[Security-Model]].

## Sandbox & Checkpoints (5) 🔒

| Tool | Description |
|------|-------------|
| `ghostdeck_sandbox_run` | Run a command in a sandboxed VM environment |
| `ghostdeck_sandbox_fan_out` | Fan out work across multiple sandboxed VMs (max 16) |
| `ghostdeck_sandbox_workspace` | Create a sandboxed workspace environment |
| `ghostdeck_fork_vm` | Fork a running VM into an independent copy |
| `ghostdeck_checkpoint` | Create a checkpoint for instant rollback |

## Screen Watch & Vision (4)

| Tool | Description |
|------|-------------|
| `ghostdeck_watch_screen` | Watch a VM screen region for changes |
| `ghostdeck_stop_watch` | Stop a screen watch |
| `ghostdeck_visual_diff` | Compare two screen captures visually |
| `ghostdeck_ocr_extract` | Extract text from a VM screen via OCR |

## IDE Integration (8)

Detection is free; connecting is 🔒 Pro.

| Tool | Description |
|------|-------------|
| `ghostdeck_detect_claude` | Detect Claude Code installation in a VM |
| `ghostdeck_detect_openai` | Detect OpenAI Codex installation in a VM |
| `ghostdeck_detect_xcode` | Detect Xcode installation in a VM |
| `ghostdeck_detect_vscode` | Detect VS Code installation in a VM |
| `ghostdeck_connect_claude` 🔒 | Connect Claude Code to a VM workspace |
| `ghostdeck_connect_openai` 🔒 | Connect OpenAI Codex to a VM workspace |
| `ghostdeck_connect_xcode` 🔒 | Connect Xcode to a VM project |
| `ghostdeck_connect_vscode` 🔒 | Connect VS Code to a VM workspace |

See [[IDE-Integrations]].

## Resource Management (4)

| Tool | Description |
|------|-------------|
| `ghostdeck_fleet_metrics` | Get resource utilization metrics across the fleet |
| `ghostdeck_fleet_recommend` | AI-powered fleet resource recommendations |
| `ghostdeck_schedule_vm` 🔒 | Schedule VM start/stop times (max 20 rules/VM) |
| `ghostdeck_fleet_usage_report` | Generate a fleet usage report |

## Bundles & Compliance (4) 🔒

| Tool | Description |
|------|-------------|
| `ghostdeck_export_bundle` | Export a VM as a portable `.ghostbundle` |
| `ghostdeck_import_bundle` | Import a VM from a bundle |
| `ghostdeck_registry` | Browse and pull from the bundle registry |
| `ghostdeck_compliance_check` | Run compliance checks against a VM |

Bundles support optional AES-256-GCM encryption — see [[Security-Model]].

## Networking & Sync (2)

| Tool | Description |
|------|-------------|
| `ghostdeck_port_forward` | Set up port forwarding between host and VM (max 32 rules) |
| `ghostdeck_live_sync` | Live-sync files between host and VM |

## Migration & AI (2)

| Tool | Description |
|------|-------------|
| `ghostdeck_migrate_vm` | Live-migrate a VM between fleet hosts |
| `ghostdeck_run_claude_code` | Install and run the Claude Code CLI inside a VM |

## Notifications & Workspace (2)

| Tool | Description |
|------|-------------|
| `ghostdeck_vm_notifications` | Subscribe to VM event notifications |
| `ghostdeck_workspace_create` | Create a multi-VM workspace (max 8 VMs) |

## Store (2)

| Tool | Description |
|------|-------------|
| `ghostdeck_pro_status` | Check Pro subscription status |
| `ghostdeck_pro_upgrade` | Initiate the Pro upgrade flow |

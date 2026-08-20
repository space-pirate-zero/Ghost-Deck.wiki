# VM Management

GhostDeck manages macOS and Linux virtual machines through Apple's Virtualization
framework. This page covers the VM model, its lifecycle, and the snapshot /
fork / checkpoint features. For the tools that drive all of this, see
[[MCP-Tool-Reference#vm-lifecycle-10]].

## The VM model

Each VM is a `GhostMachine` with the following configuration:

| Field | Type | Default | Notes |
|---|---|---|---|
| `name` | String | — | 1–63 chars, must be unique |
| `guestOS` | enum | — | see below |
| `cpuCount` | Int | 4 | 1–16 |
| `memoryGB` | Int | 8 | 4–128 |
| `diskSizeGB` | Int | 64 | 16–2048 |
| `networkMode` | enum | `NAT` | see [[Networking-and-Fleet-Mesh]] |
| `enableClipboardSync` | Bool | true | filtered clipboard bridge |
| `enableDisplayBridge` | Bool | true | pipe display to host |
| `autoStartSSH` | Bool | true | bring up SSH on boot |
| `rosettaEnabled` | Bool | false | forced true for x86 Linux guests |
| `snapshotOnShutdown` | Bool | true | auto-snapshot on graceful stop |
| `sharedDirectories` | list | — | VirtioFS host→guest mounts |

### Guest OS types

| Value | Display | Notes |
|---|---|---|
| `macOS` | macOS | Apple Silicon native; guest count is capped (see limits) |
| `linux-arm64` | Linux ARM64 | native ARM Linux |
| `linux-x86-rosetta` | Linux x86 (Rosetta) | runs x86 binaries via Rosetta; `rosettaEnabled` forced on |

Default guest mount path: `/Volumes/GhostShared` (macOS) or `/mnt/ghost-shared`
(Linux).

## Limits

Validation is enforced when a VM is created or configured:

- **CPU:** 1–16 cores
- **Memory:** 4–128 GB
- **Disk:** 16–2048 GB (materialized as a sparse `disk.img`)
- **macOS guests per host:** 2 (Apple licensing / resource guard)
- **Free tier:** 2 VMs total (Pro removes this — see [[MCP-Server]])

## Lifecycle states

```
stopped ──▶ starting ──▶ running ──▶ paused
   ▲            │           │  │        │
   │            ▼           │  ▼        ▼
   └────────  error         │ saving  (resume/stop)
                            │  │
                            │  ▼
                            │ saved ──▶ restoring ──▶ running
                            ▼
                          stopped
```

Valid transitions:

| From | To |
|---|---|
| `stopped` | `starting` |
| `starting` | `running`, `error` |
| `running` | `paused`, `stopped`, `saving`, `error` |
| `paused` | `running`, `stopped` |
| `saving` | `saved`, `error` |
| `saved` | `restoring`, `starting`, `stopped` |
| `restoring` | `running`, `error` |
| `error` | `stopped` |

Illegal transitions are rejected by the engine. `starting`, `saving`, and
`restoring` are transient states; `running` and `paused` are active.

## Storage layout

VMs live under GhostDeck's Application Support directory (resolved by the app's
sandbox — see [[Configuration-Reference#on-disk-layout]]). Per VM:

```
VMs/<uuid>/
├── config.json         # VM configuration (JSON, epoch-second dates)
├── disk.img            # sparse disk image
├── save.vzsave         # saved machine state (after a save)
└── snapshots/
    └── <name>/disk.img # one directory per snapshot
```

## Snapshots, forks, and checkpoints

### Snapshots
`ghostdeck_snapshot_vm` captures a named, point-in-time copy of the VM's disk;
`ghostdeck_revert_vm` restores it. Reverting truncates any snapshots taken after
the target (you roll back the timeline). A snapshot is also taken automatically
on graceful shutdown when `snapshotOnShutdown` is set.

> **Implementation note:** snapshots are currently full copies of `disk.img`
> into `snapshots/<name>/`, so each one consumes disk space proportional to the
> image. Budget storage accordingly.

### Forking
`ghostdeck_fork_vm` branches a **running** VM into an independent copy: it
snapshots a `fork-point-<n>`, then clones the disk and SSH config into a new VM
named `<name>-fork-<n>`. The original and the fork run independently — useful for
exploring divergent states or fanning out experiments.

### Checkpoints
Continuous checkpointing snapshots a running/paused VM on an interval for instant
rollback:

- **Interval:** default 300 s (min 60 s, max 3600 s)
- **Retention:** up to 100 checkpoints per VM (oldest evicted first)
- Reverting to a checkpoint truncates later checkpoints, and you can diff two
  checkpoints to see added/modified/deleted files.

## Sharing directories

`ghostdeck_mount_directory` mounts a host directory into a VM over VirtioFS;
`ghostdeck_list_mounts` lists active mounts. Combined with `ghostdeck_live_sync`,
this keeps host and guest files in step (respecting ignore patterns like `.git`
and `node_modules` — see [[Configuration-Reference]]).

# Networking & Fleet Mesh

GhostDeck gives each VM a network (or deliberately none), and links GhostDeck
hosts into a **fleet** so you can orchestrate VMs across machines from any one of
them. This page covers both.

## Per-VM network modes

Set with `ghostdeck_create_vm` / `ghostdeck_configure_vm`.

| Mode | Value | Behavior |
|---|---|---|
| **NAT** (default) | `NAT` | VM on a private `192.168.64.0/24` subnet via kernel-level NAT |
| **Bridged** | `bridged` | VM appears as a first-class device on the host's physical network (requires networking entitlement) |
| **vmnet Custom** | `vmnet-custom` | Custom VM-to-VM logical network topologies (macOS 26+) |
| **Isolated** | `isolated` | **No network device at all** — fully air-gapped, zero inbound/outbound |

Use `isolated` for genuinely offline sandbox execution of untrusted code — it is
the only mode that provides no network access.

## Port forwarding

`ghostdeck_port_forward` maps host ports to VM ports (up to 32 rules; host ports
10000–65535). Common dev ports (80, 443, 3000, 5173, 8080, 8443) are auto-detected.

## The fleet mesh

Every GhostDeck host advertises itself over Bonjour as `_ghostdeck._tcp` using
Network.framework. Hosts on the same logical mesh discover each other
automatically — no manual IP configuration.

### Discovery and grouping

- Advertising publishes a TXT record with the host's ID, VM counts, CPU/memory
  availability, version, and a derived **mesh ID** tag.
- Only hosts whose mesh ID matches the local one surface in discovery. This is a
  **grouping filter, not authentication** — the actual security is the TLS-PSK
  handshake below.
- A host never shows itself in its own fleet list.
- Limits: up to 50 concurrent connections, 1 MiB max framed message, 10 s
  transmit timeout.

### Authentication (TLS-PSK)

The mesh secret is **never broadcast**. Peers authenticate with a **TLS 1.2
PSK handshake**:

- The pre-shared key is derived from the mesh secret via **HKDF-SHA256**
  (salt `GHOSTDECK-MESH-v1`, info `mesh-psk`, 32 bytes).
- The broadcast **mesh ID** is a *separate* HKDF expansion (info `mesh-id`, 16
  bytes) — so what's advertised can't be used to recover the PSK.
- The ciphersuite is pinned to `TLS_PSK_WITH_AES_128_GCM_SHA256`, with TLS min
  and max both pinned to 1.2 (no downgrade to an unauthenticated config).
- **Headless MCP mode has no mesh secret**, so it refuses to advertise or
  transmit rather than falling back to plaintext.
- As an app-layer backstop, inbound commands must carry a matching Apple ID hash;
  an empty local hash rejects *all* inbound commands.

### Controlling remote VMs

Fleet operations are issued as signed `MeshCommand`s (they expire after 30 s and
can't be re-relayed to a third host). Available actions map to the fleet tools:

| Tool | Action |
|---|---|
| `ghostdeck_fleet_status` | list all fleet hosts + resource stats |
| `ghostdeck_fleet_host_detail` | details for one host |
| `ghostdeck_fleet_remote_start` / `_stop` / `_pause` | control a VM on a remote host |
| `ghostdeck_fleet_remote_list` | list VMs on a remote host |
| `ghostdeck_fleet_deploy` | auto-select the best host and deploy |
| `ghostdeck_sync_config` | push profiles to peers |
| `ghostdeck_migrate_vm` | live-migrate a VM between hosts |

Placement (`deploy`) picks the best host by available CPU/memory. Inbound VM
names and snapshot names are sanitized, and CPU/memory requests are bounds-checked.

### Destructive-action gating

Only **destroy** and **transfer** count as destructive mesh actions. They are
**disabled by default** and rejected even after a successful TLS-PSK handshake,
unless you explicitly opt in (Settings → Mesh, or the
`ghostdeck.mesh.allowRemoteDestructiveActions` preference). This is a defense
against a compromised peer or a stolen mesh secret — a remote host cannot destroy
or move your VMs unless you've turned it on.

## Heartbeats

Each host re-advertises fresh stats every 5 seconds and prunes peers that miss 3
consecutive heartbeats, so the fleet view reflects live capacity.

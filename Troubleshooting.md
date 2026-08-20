# Troubleshooting

## Build fails with a Swift version error

The package requires **Swift 6.0+**. If your active Xcode ships Swift 5.x:

```bash
sudo xcode-select -s /Applications/Xcode_16.app
swift --version   # confirm Swift 6.x
```

The `Makefile` also auto-probes for a Swift 6+ toolchain and errors clearly if
none is found. See [[Development]].

## The menu bar icon doesn't appear

GhostDeck is an `LSUIElement` app — it has **no Dock icon** by design. Look for
the ghost/pirate glyph in the macOS menu bar. If it's still missing, confirm the
process is running and check `swift run GhostDeckApp` output for errors.

## VM won't start / Virtualization errors

- Virtualization requires a supported machine — use Apple Silicon.
- macOS guests are limited to **2 per host**. Creating a third macOS VM is
  rejected (`macOSVMLimitReached`).
- Check the VM isn't in `error` state; the only valid transition out of `error`
  is back to `stopped`. See [[VM-Management#lifecycle-states]].

## "Tool requires GhostDeck Pro" (error -32001)

That tool is Pro-gated and you're on the free tier. Either use the free-tier
equivalent or upgrade. The free tier is also capped at 2 VMs. See
[[MCP-Tool-Reference]] for which tools are gated.

## MCP client can't reach the server

- Confirm you launched it with the `--mcp` flag; without it, the binary runs the
  menu bar app, not the server.
- The transport is **stdio only** — there's no TCP port to connect to. Your
  client must spawn `GhostDeckApp --mcp` and speak newline-delimited JSON-RPC.
- Requests over **1 MB** are rejected; tool calls time out after **120 s**.

See [[MCP-Server]].

## Fleet hosts don't see each other

- Both hosts must share the same **mesh secret** (the `mesh ID` derived from it
  must match) — discovery only surfaces same-mesh hosts.
- The **headless MCP mode has no mesh secret**, so it won't advertise or connect
  over the mesh.
- Local network permission must be granted (prompted on first launch).
- Hosts that miss 3 consecutive 5-second heartbeats are pruned. See
  [[Networking-and-Fleet-Mesh]].

## Remote destroy/transfer is rejected

Destructive mesh actions are **disabled by default**. Enable them in
Settings → Mesh (or via the `ghostdeck.mesh.allowRemoteDestructiveActions`
preference) — but only if you trust every host on the mesh. See
[[Security-Model]].

## Clipboard sync "loses" content

If copied content matches a sensitive pattern (API key, private key, token, card
number, …), the clipboard bridge **intentionally drops it** to avoid leaking
secrets into or out of a VM. This is expected behavior. See [[Security-Model]].

## Bundle import fails integrity check

For encrypted bundles the SHA-256 integrity check is always enforced and can't be
skipped; a wrong passphrase, tampering, reordering, or truncation all fail
authentication and the half-imported VM is destroyed. Re-export the bundle and
verify the passphrase. See [[Security-Model#vm-bundle-encryption]].

## Still stuck?

Search existing issues, then open a new one with the [bug report form](https://github.com/space-pirate-zero/Ghost-Deck/issues/new/choose)
— include your macOS version, chip, Swift/Xcode version, and the exact tool call
or steps. For security issues, use private reporting instead (see [[Security-Model]]).

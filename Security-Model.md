# Security Model

GhostDeck runs workloads inside VMs and exposes host operations to AI agents over
MCP, so it treats isolation, secret hygiene, and authenticated networking as
first-class concerns. This page describes the mechanisms. To **report** a
vulnerability, see [SECURITY.md](https://github.com/space-pirate-zero/Ghost-Deck/blob/main/SECURITY.md).

## Clipboard content filtering

The clipboard bridge scans content **in both directions** (host→guest and
guest→host) and blocks anything matching a sensitive pattern — the transfer is
dropped rather than leaked. Patterns detected include:

- Credit-card numbers and US SSNs
- Generic API keys (`sk-`/`pk-`/`api_key=…`), AWS keys (`AKIA…`)
- Private keys (`-----BEGIN … PRIVATE KEY-----`)
- GitHub tokens (`ghp_`, `github_pat_`, `gho_/ghu_/ghs_/ghr_`)
- Anthropic keys (`sk-ant-…`), Slack tokens (`xox[baprs]-…`), Stripe live keys
  (`sk_live_/pk_live_/rk_live_`)
- Google OAuth (`ya29.…`), JWTs (`eyJ….….…`), and `Authorization: Bearer/Basic` headers

Clipboard payloads are transported base64-encoded and single-quote wrapped, which
prevents shell injection through clipboard contents.

## SSH

- **Ed25519** keypairs are generated per VM (via `ssh-keygen`, empty passphrase,
  private key `chmod 600`), stored under GhostDeck's `ssh/` directory.
- `ghostdeck_rotate_ssh_key` removes the old keys and regenerates; fingerprints
  use SHA-256.
- SSH connections are hardened: `StrictHostKeyChecking=yes`, a per-VM
  `known_hosts` file, host-key pinning via `ssh-keyscan`, `ConnectTimeout=10`,
  and multiplexed control sockets.
- Shell arguments are sanitized through an allowlist
  (`SSHExecutor.sanitizeShellArg` keeps only letters, digits, `- _ . /`); the
  `ghostdeck_ssh_exec` working directory is single-quote escaped.

## VM bundle encryption

Exported VM bundles (`ghostdeck_export_bundle`) can be encrypted:

- **AES-256-GCM**, streamed in **4 MiB** chunks.
- Key derivation: **PBKDF2-HMAC-SHA256** with **210,000** iterations (OWASP 2023
  guidance) over a 16-byte random salt.
- Each chunk is sealed with a fresh nonce and additional authenticated data
  binding its stream index; a sealed trailer binds the total chunk count — so
  reordering, truncation, or tampering all fail authentication on import.
- A **SHA-256** integrity hash is always computed over the plaintext disk.
  Integrity is *always* enforced for encrypted bundles on import (you can't opt
  out), and a mismatch destroys the half-imported VM and aborts.
- Plaintext bundles record method `none` and remain SHA-256 integrity-checked.

## Binary hardening (Release builds only)

- **String obfuscation:** sensitive constants (product ID, Bonjour service type,
  bundle ID) are XOR-obfuscated to raise the bar against casual reverse
  engineering. This is intentionally *not* cryptographic — it deters casual
  inspection, nothing more.
- **Anti-debug:** `RuntimeGuard` (active only in Release) checks the `P_TRACED`
  flag via `sysctl`; on detecting an attached debugger it posts a notification
  and terminates the app.
- **Injection signal:** the guard also exposes the loaded-dylib count as a signal
  that can indicate injection. (It reports the signal; it does not by itself
  enforce a hard threshold.)

## MCP entitlement enforcement

Pro-gated tools are rejected **at the MCP router**, before execution, with error
`-32001`. The free tier is additionally capped at 2 VMs. See [[MCP-Server]] and
[[MCP-Tool-Reference]] for which tools are gated.

## Network isolation

The `isolated` network mode attaches no network device at all, for genuinely
air-gapped execution of untrusted code. Fleet networking is authenticated with
TLS-PSK, and destructive remote actions are disabled by default — see
[[Networking-and-Fleet-Mesh]].

## Reporting a vulnerability

Please report security issues **privately** via GitHub's private vulnerability
reporting — not a public issue. Details and scope are in
[SECURITY.md](https://github.com/space-pirate-zero/Ghost-Deck/blob/main/SECURITY.md).

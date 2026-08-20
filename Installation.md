# Installation

## Requirements

| Requirement | Details |
|---|---|
| macOS | 15.0 (Sequoia) or later |
| Chip | Apple Silicon (ARM64) strongly recommended |
| Toolchain | Swift 6.0+ (Xcode 16+) to build from source |
| Entitlements | Virtualization + App Sandbox (built in) |

Apple's Virtualization framework requires a machine that supports it; Apple
Silicon is the tested target. Running macOS guests additionally requires macOS
restore images and complies with Apple's licensing (macOS guests on Apple
Silicon hosts only).

## Option A — build from source

```bash
git clone https://github.com/space-pirate-zero/Ghost-Deck.git
cd ghostdeck

# Debug build via Swift Package Manager
swift build

# Launch the menu bar app
swift run GhostDeckApp
```

Run the test suite to confirm everything is healthy:

```bash
swift test
```

### Building the signed app bundle

The SwiftPM build above is enough for development. To produce a signed `.app`
(for distribution or TestFlight) the project uses XcodeGen + xcodebuild, driven
by the `Makefile`. Set your **own** Apple Developer Team ID first — the repo does
not hardcode one:

```bash
export DEVELOPMENT_TEAM=XXXXXXXXXX   # your 10-char Team ID
make archive TEAM_ID=$DEVELOPMENT_TEAM
```

See [[Development]] for the full build/release target list and [[Configuration-Reference]]
for every environment variable.

## Option B — released build

Grab a signed, notarized build from the project's **Releases** page (when
available) and drag `GhostDeck.app` into `/Applications`.

## First launch

GhostDeck is a menu bar app (`LSUIElement` — no Dock icon). After launch, look
for the ghost/pirate glyph in the macOS menu bar. On first run it will:

1. Ask permission to use the local network (for the Bonjour [[Networking-and-Fleet-Mesh|fleet mesh]]).
2. Create its runtime data directory (see [[Configuration-Reference]] for the layout).

Continue to [[Getting-Started]] to create your first VM.

## Verifying the install

```bash
# Confirm the MCP server starts and speaks stdio
swift run GhostDeckApp --mcp
```

If it starts and waits for JSON-RPC on stdin, the MCP server is working — wire it
into a client via [[MCP-Server]].

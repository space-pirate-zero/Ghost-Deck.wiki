# Development

How to build, run, lint, and release GhostDeck from source. For contribution
workflow and standards, see [[Contributing]].

## Prerequisites

- macOS 15+ (Sequoia), Apple Silicon recommended
- Swift 6.0+ toolchain (Xcode 16+)
- [SwiftLint](https://github.com/realm/SwiftLint) — `brew install swiftlint`
- [XcodeGen](https://github.com/yonaskolb/XcodeGen) — only for the signed app path

## Everyday commands

```bash
swift build                     # debug build (SwiftPM)
swift run GhostDeckApp          # run the menu bar app
swift run GhostDeckApp --mcp    # run as headless MCP server
swift test                      # full test suite
```

## Make targets

The `Makefile` wraps the common workflows:

| Target | What it does |
|---|---|
| `make build` | Debug build via SwiftPM |
| `make test` | Full test suite |
| `make test-unit` / `make test-ui` / `make test-e2e` | One test target |
| `make lint` | SwiftLint (skips gracefully if not installed) |
| `make check-secrets` | Scan the tree for committed secrets (fails closed) |
| `make ci` | **lint → build → test → secrets scan** (what CI runs) |
| `make archive` | Signed `.xcarchive` (needs `TEAM_ID`) |
| `make release-hardened` | Stripped, anti-debug release build |
| `make notarize` | Notarize for direct distribution |
| `make testflight` / `make appstore` | Upload to TestFlight / App Store |

Always run `make ci` before opening a pull request — it's exactly what the
GitHub Actions workflow runs.

## Toolchain note (Swift 6)

The package requires **Swift 6.0+**. If your active `xcode-select` points at an
Xcode that only ships Swift 5.x, the `Makefile` auto-probes for a Swift 6+
toolchain and falls back to a bundled Xcode toolchain; if none is found it errors
with a clear message. To be explicit:

```bash
sudo xcode-select -s /Applications/Xcode_16.app
swift --version   # should report Swift 6.x
```

## Signing configuration

The repo hardcodes **no** Apple Team ID. Set your own before any signed build:

```bash
export DEVELOPMENT_TEAM=XXXXXXXXXX
make archive TEAM_ID=$DEVELOPMENT_TEAM
```

App Store Connect targets read `ASC_KEY_ID`, `ASC_ISSUER_ID`, and `ASC_KEY_FILE`
from the environment. See [[Configuration-Reference#release--signing-environment-variables]].
Never commit `.p8` keys, certificates, or `.env` files.

## Continuous integration

`.github/workflows/ci.yml` runs `make ci` on macOS 15 with a Swift 6 toolchain
for every push and pull request to `main` — SwiftLint, build, the full test
suite, and the secrets scan.

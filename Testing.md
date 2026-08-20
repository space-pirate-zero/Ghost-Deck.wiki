# Testing

GhostDeck has an extensive test suite — **3,727 tests across 213 files** — all
written with Apple's **Swift Testing** framework (`@Test`, `@Suite`, `#expect`).

## Running tests

```bash
swift test                      # everything
swift test --filter UnitTests   # one target
swift test --filter E2ETests
swift test --filter UITests
# or
make test  /  make test-unit  /  make test-e2e  /  make test-ui
```

## Test targets

| Target | Files | Focus |
|---|---|---|
| `UnitTests` | 119 | Models, services, MCP tools, security, schema validation — fast and isolated, no I/O |
| `E2ETests` | 55 | MCP product tests for every tool, VM lifecycle, fleet ops, workflows, concurrency, error handling, security |
| `UITests` | 39 | View-model behavior, design tokens, localization, UI state models |

## Coverage bar

| Layer | Target |
|---|---|
| Core library (`GhostDeckCore`) | 85%+ |
| MCP tools | 100% E2E coverage (a product test per tool) |
| UI layer (SwiftUI) | 70%+ |
| Security (obfuscation, anti-debug) | 100% |

## How the suite is structured

- Services are actors behind protocols (`VMEngineProtocol`, `CommandExecutor`,
  …), so tests inject mocks instead of touching real VMs or the network.
- Every MCP tool has an E2E "product test" that exercises it through the router,
  which is how the 100% tool coverage target is met.
- Security tests include fixtures for the clipboard secret-scrubber and shell
  sanitization (you'll see synthetic keys like `AKIAIOSFODNN7EXAMPLE` — these are
  deliberate test inputs, not real secrets).

## Expectations for contributions

New behavior needs tests, and `make ci` (which runs the full suite plus lint and
the secrets scan) must pass before a PR is merged. See [[Contributing]].

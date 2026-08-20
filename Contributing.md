# Contributing

The authoritative guide lives in the repository at
[CONTRIBUTING.md](https://github.com/space-pirate-zero/Ghost-Deck/blob/main/CONTRIBUTING.md).
This page is a quick orientation.

## The short version

1. Fork and clone, then build: `swift build && swift test`.
2. Make your change with tests (Swift Testing: `@Test`, `@Suite`, `#expect`).
3. Run the full gate locally — this is exactly what CI runs:
   ```bash
   make ci   # lint → build → test → secrets scan
   ```
4. Open a pull request referencing the issue it addresses. Discuss substantial or
   architectural changes in an issue first.

## Standards

- **Tests first.** Keep the coverage bar (core 85%+, MCP tools 100% E2E,
  security 100%). See [[Testing]].
- **Every VM operation is an MCP tool.** New capabilities ship as an MCP tool with
  a matching E2E product test. See [[MCP-Tool-Reference]].
- **No secrets, ever.** Never commit `.p8` keys, certificates, `.env` files, or
  credentials — `make ci` fails closed on any finding.
- **Match the style.** SwiftLint must pass with no new warnings.
- **Accessibility.** Preserve VoiceOver labels and route animation through
  `AdaptiveAnimation` (respect reduce-motion). See [[Design-System]].

## Related pages

- [[Development]] — build, run, and release workflows
- [[Architecture]] — how the codebase is organized
- [[Testing]] — the test suite and how to run it

Security issues should be reported privately — see [[Security-Model]], not a
public issue or PR.

# Contributing

Thanks for your interest in contributing to MUDdown! This page covers the workflow and conventions.

## Quick Start

Requires Node.js 22.23.4 or newer.

```bash
git clone https://github.com/MUDdown/MUDdown.git
cd MUDdown
npm install
npx turbo run build
(cd packages/e2e && npx playwright install chromium)   # once per machine; on Linux add --with-deps
npm run test:all
```

## Developer Certificate of Origin (DCO)

All commits **must** include a `Signed-off-by` line. Use the `-s` flag:

```bash
git commit -s -m "feat: add new feature"
```

This certifies that you wrote the code or have the right to submit it. A CI check enforces this on all PRs. See [`DCO`](https://github.com/MUDdown/MUDdown/blob/main/DCO) and [`CONTRIBUTING.md`](https://github.com/MUDdown/MUDdown/blob/main/CONTRIBUTING.md) for details.

## Branch Conventions

- `main` — Production branch, always passing
- Feature branches — `feat/<description>`, `fix/<description>`, `refactor/<description>`
- PRs are squash-merged to keep history clean

## Commit Messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

| Prefix | Use For |
|--------|---------|
| `feat:` | New features |
| `fix:` | Bug fixes |
| `refactor:` | Code restructuring |
| `test:` | Adding or updating tests |
| `docs:` | Documentation changes |
| `chore:` | Build, CI, dependency updates |

## Testing

Unit tests use **vitest**. The end-to-end suites in `packages/e2e` run against a private server: protocol tests on a fixture world, and Playwright tests on the `/play` and `/connect` web clients. Every PR must pass all of them.

The browser tests need Chromium once per machine: `cd packages/e2e && npx playwright install chromium` (on Linux, add `--with-deps` for the system libraries).

```bash
# Run the unit, end-to-end and browser suites (unchanged packages are skipped)
npm run test:all

# Run one suite
npx turbo run test           # unit
npx turbo run test:e2e       # protocol tests
npx turbo run test:browser   # Playwright tests on /play and /connect

# Run specific package tests
cd packages/server && npx vitest run
cd packages/parser && npx vitest run
cd packages/telnet && npx vitest run
cd packages/client && npx vitest run
cd packages/mcp && npx vitest run

# Run a specific test file
cd packages/server && npx vitest run tests/find-item.test.ts
```

### Telnet Client Tests

The telnet web client has three layers of tests:

- `packages/telnet` and `packages/client` unit tests (vitest)
- `packages/e2e/protocol/telnet-session.test.ts` — `TelnetSession` against the harness's stub telnet game (`startTelnetStub`, scripted by hand); `telnet-links.test.ts` beside it covers links
- `packages/e2e/browser/connect.spec.ts` and `connect-links.spec.ts` — Playwright tests on `/connect`

To try the page against a real telnet game locally, run the stand-in relay:

```bash
npx muddown-harness relay --target <host:port> [--port <n>]
```

It listens on `localhost` only, pipes to the one target chosen at start-up, and refuses pages served from other origins. It prints a `wsUrl` to enter on `/connect`. Never commit text captured from a real game; write stub scripts by hand.

To try links by hand without a real game, run a stub that plays a room with every kind of link, and enter the `wsUrl` it prints on `/connect`:

```bash
npx muddown-harness stub --script links
```

### Testing Guidelines

- **New features** require new or updated tests
- **Pure helpers** go in `packages/server/src/helpers.ts` so they're testable without WebSocket mocking
- **World data tests** use temporary fixture directories (via `mkdtempSync`)
- **World integrity** is validated by `world-integrity.test.ts` (bidirectional exits, cross-references)
- Test files cover a single concern, one file per topic

## TypeScript Conventions

- **Target**: ES2022, **Module**: ESNext, **Resolution**: bundler
- **Strict mode** enabled; avoid `any`
- Use `type` imports: `import type { Foo } from "./bar.js"`
- Node.js built-ins use `node:` prefix: `import { randomUUID } from "node:crypto"`
- File extensions in imports: `.js` (TypeScript resolves `.ts` → `.js`)
- Prefer discriminated unions over optional fields for variant types
- Don't use `as` assertions when a type guard works

## PR Workflow

1. Fork the repository and create a feature branch from `main`
2. Make your changes, add tests
3. Run `npm run test:all` — all tests must pass
4. Commit with DCO sign-off (`git commit -s`)
5. Push to your fork and open a PR against `main`
6. Address review feedback
7. PR is squash-merged when approved

## What Can I Contribute?

- **Game content**: New rooms, items, NPCs (see [Adding Content](Adding-Content))
- **Bug fixes**: Check the [Issues](https://github.com/MUDdown/MUDdown/issues) page
- **Features**: See the [PROJECT_PLAN.md](https://github.com/MUDdown/MUDdown/blob/main/PROJECT_PLAN.md) roadmap
- **Documentation**: This wiki, code comments, README updates
- **Tests**: Improve coverage, add edge case tests
- **Accessibility**: ARIA improvements, screenreader testing

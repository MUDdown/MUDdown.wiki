# Contributing

Thanks for your interest in contributing to MUDdown! This page covers the workflow and conventions.

## Quick Start

Requires Node.js 22.23.4 or newer.

```bash
git clone https://github.com/MUDdown/MUDdown.git
cd MUDdown
npm install
npx turbo run build
npx turbo run test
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

All packages use **vitest**. Every PR must pass all tests.

```bash
# Run all tests
npx turbo run test

# Run specific package tests
cd packages/server && npx vitest run
cd packages/parser && npx vitest run
cd packages/client && npx vitest run
cd packages/mcp && npx vitest run

# Run a specific test file
cd packages/server && npx vitest run tests/find-item.test.ts
```

### Testing Guidelines

- **New features** require new or updated tests
- **Pure helpers** go in `packages/server/src/helpers.ts` so they're testable without WebSocket mocking
- **World data tests** use temporary fixture directories (via `mkdtempSync`)
- **World integrity** is validated by `world-integrity.test.ts` (bidirectional exits, cross-references)
- Test files cover a single concern, one file per topic
- **Test count**: The features page (`apps/website/src/pages/features.astro`) displays the total test count. After adding or removing tests, run `npx turbo run test` and update the count to match the sum of all passing tests

## TypeScript Conventions

- **Target**: ES2022, **Module**: ESNext, **Resolution**: bundler
- **Strict mode** enabled; avoid `any`
- Use `type` imports: `import type { Foo } from "./bar.js"`
- Node.js built-ins use `node:` prefix: `import { randomUUID } from "node:crypto"`
- File extensions in imports: `.js` (TypeScript resolves `.ts` → `.js`)
- Prefer discriminated unions over optional fields for variant types
- Don't use `as` assertions when a type guard works

## PR Workflow

1. Create a feature branch from `main`
2. Make your changes, add tests
3. Run `npx turbo run test` — all tests must pass
4. Commit with DCO sign-off (`git commit -s`)
5. Push and open a PR against `main`
6. Address review feedback
7. PR is squash-merged when approved

## What Can I Contribute?

- **Game content**: New rooms, items, NPCs (see [Adding Content](Adding-Content))
- **Bug fixes**: Check the [Issues](https://github.com/MUDdown/MUDdown/issues) page
- **Features**: See the [PROJECT_PLAN.md](https://github.com/MUDdown/MUDdown/blob/main/PROJECT_PLAN.md) roadmap
- **Documentation**: This wiki, code comments, README updates
- **Tests**: Improve coverage, add edge case tests
- **Accessibility**: ARIA improvements, screenreader testing

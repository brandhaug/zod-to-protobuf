# AGENTS.md

## Project Overview

**zod-to-protobuf** converts Zod 4 schemas to Protocol Buffer (proto3) definitions. Single-package TypeScript library published to npm.

- **Source:** `src/index.ts` (single file) · **Tests:** `test/index.test.ts` · **Build output:** `dist/`

## Setup

```sh
bun install
```

**Bun >= 1.4.4 required** for `bun check`. Dependency versions are pinned via the `catalog` block in `package.json`; dep bumps flow through the catalog-update automation.

## Development Commands

| Command             | Description                          |
| ------------------- | ------------------------------------ |
| `npm run build`     | Compile TypeScript to `dist/`        |
| `npm run lint`      | Run oxlint with type-aware checks    |
| `npm run typecheck` | Check types with Bun                 |
| `npm run format`    | Format with oxfmt (write mode)       |
| `npm test`          | Run Bun tests                        |
| `npm run validate`  | Lint + typecheck + tests + dead code |

## Testing

Tests run with **Bun's built-in runner** (`bun test`); filter with `bun test -t "test name"`.

After a change, run `npm run test:changed` (tests affected by uncommitted edits). Before opening a PR, run `npm run test:branch` (affected versus `origin/master`). Run the full `npm test` once before finishing; CI always runs the full suite.

Tests compare generated protobuf output strings against expected values. Always verify the full protobuf output matches expectations.

## Code Standards

- Strict oxlint with anti-slop rules: `src/` must stay lint-clean. Prefer real refactors over suppressions. The plugin is vendored; see [tooling/anti-slop/README.md](tooling/anti-slop/README.md) before updating it.
- Formatting is enforced only by the git pre-commit hook (`.githooks/pre-commit`: `oxfmt --write` + `oxlint --fix`), never in CI.

## PR Guidelines

- Target branch: `master`. CI runs lint + typecheck + tests + build; run `npm run validate` before submitting. Keep `tsc` for JavaScript and declaration output; `bun check` does not emit files.

## Commit & Release Conventions

- Commits and PR titles must follow [Conventional Commits](https://www.conventionalcommits.org/) (`type(scope): subject`, breaking via `!` or `BREAKING CHANGE:` footer), enforced by the PR Gate workflow (`.github/workflows/pr-gate.yml`).
- Releases via [release-please](https://github.com/googleapis/release-please-action): merging Conventional Commits to `master` opens a release PR titled `chore(master): release ...`; merging it tags and publishes.
- `CLAUDE.md` is a symlink to this file.

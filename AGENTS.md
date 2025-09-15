# Repository Guidelines

## Project Structure & Module Organization
- `src/` – application code organized by feature (e.g., `src/auth/`, `src/api/`).
- `tests/` – mirrors `src/` (e.g., `tests/api/`), plus fixtures.
- `scripts/` – small dev/CI helpers (bash or Node/Python).
- `docs/` – architecture notes and ADRs.
- `assets/` – static files (images, sample data).
- `.github/` – workflows, issue/PR templates.

## Build, Test, and Development Commands
Use Make targets for consistency (provide equivalents if you prefer npm/pip):
- `make setup` – install toolchain and deps.
- `make build` – compile/package or type-check.
- `make test` – run unit tests with coverage.
- `make lint` – run formatters/linters and fail on errors.
- `make run` – start the app locally (reads `.env`).
Example: `MAKEFLAGS=--no-builtin-rules make test`.

## Coding Style & Naming Conventions
- Indentation: 2 spaces (JS/TS), 4 spaces (Python). No tabs.
- Naming: `snake_case` (Python), `camelCase` (vars/functions in JS/TS), `PascalCase` (types/classes), `kebab-case` for CLI files.
- Imports: prefer absolute module paths within `src/`.
- Formatting/Linting: Prettier + ESLint (JS/TS) or Black + Ruff (Python). Run `make lint` before pushing.

## Testing Guidelines
- Frameworks: Jest/Vitest (JS/TS) or pytest (Python).
- Location: place tests under `tests/` mirroring `src/`.
- Naming: `*.test.ts` or `test_*.py`.
- Coverage: target ≥90% on changed lines; add regression tests for bug fixes.
- Quick start: `make test` or `pytest -q` / `vitest run`.

## Commit & Pull Request Guidelines
- Use Conventional Commits: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`.
- Keep commits small and scoped; include rationale in body.
- PRs: link issues, describe approach and tradeoffs, include screenshots/logs for UX/CLI changes, and checklist: tests pass, `make lint` clean.

## Security & Configuration Tips
- Do not commit secrets. Use `.env` and provide `.env.example`.
- Pin dependencies; run `npm audit` / `pip-audit` in CI.

## Agent-Specific Instructions
- Make minimal, focused diffs; follow this guide’s structure.
- Prefer `rg` for search and read files in ≤250-line chunks.
- Use `apply_patch` for changes; update tests and docs alongside code.

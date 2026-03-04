# Repository Guidelines

## Project Structure & Module Organization
This repository is currently a bootstrap workspace. Keep the layout predictable as code is added:
- `src/`: application or library code, organized by feature/module.
- `tests/`: automated tests mirroring `src/` paths.
- `scripts/`: local automation (setup, lint, test, release helpers).
- `docs/`: architecture notes, ADRs, and contributor docs.
- `assets/` (optional): static files used by the app.

Example:
`src/auth/login.py` should have a related test like `tests/auth/test_login.py`.

## Build, Test, and Development Commands
No build system is committed yet. New contributions must add and document a consistent command set. Prefer a single entrypoint (Makefile, npm scripts, or task runner) with at least:
- `build`: produce distributable artifacts.
- `test`: run all automated tests.
- `lint`: run formatting and static checks.
- `dev`: run the project locally.

If using a Makefile, standard targets should look like:
```sh
make build
make test
make lint
make dev
```

## Coding Style & Naming Conventions
- Use 4 spaces for indentation unless the language standard requires otherwise.
- Keep modules focused; avoid files that mix unrelated concerns.
- Name files and directories consistently (`snake_case` for Python, `kebab-case` for frontend assets).
- Prefer descriptive identifiers (`user_session_token`, not `tmp`).
- Add a formatter/linter early (for example: `black`/`ruff`, `prettier`/`eslint`) and run it in CI.

## Testing Guidelines
- Place tests under `tests/` and mirror source structure.
- Name tests clearly (`test_<behavior>`).
- Include unit tests for new logic and regression tests for bug fixes.
- Target meaningful coverage on changed code; do not merge untested behavior changes.

## Commit & Pull Request Guidelines
Git metadata is not initialized in this workspace yet, so no local history conventions exist. Use Conventional Commits from the start:
- `feat: add token refresh handler`
- `fix: handle empty config path`
- `docs: update setup steps`

PRs should include:
- concise summary of what changed and why,
- linked issue/ticket (if available),
- test evidence (command + result),
- screenshots or logs for UI/behavior changes.

## Security & Configuration Tips
- Never commit secrets; use `.env.example` for required variables.
- Pin tool/dependency versions where possible.
- Review third-party dependencies before adding them.

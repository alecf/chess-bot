# Agent rules

This file is the single home for rules that apply to AI coding agents working in
this repository. `CLAUDE.md` only imports it.

## Project layout

- `src/` – Next.js frontend (TypeScript, React, Tailwind CSS).
- `backend/` – FastAPI backend (Python, managed with `uv`).

## Package manager

The frontend uses Bun. Install with `bun install` and run scripts with
`bun run <script>`; commit `bun.lock`.

## Linting and formatting

Biome is the only linter and formatter for the frontend (`biome.json`).
`bun run lint` runs `biome check`; `bun run lint:fix` applies safe fixes.
Ruff lints and formats the Python backend.

## Checks

Run these before committing and fix anything they report:

- Frontend: `bun run lint`, `bunx tsc --noEmit`, `bun run build`
- Backend (from `backend/`): `uv run pytest -v`, `uv run ruff check .`,
  `uv run ruff format --check .`

## Code review before every pull request

Before opening any pull request, run `/code-review` in a fresh subagent (one that
has not seen the work, so its review is not anchored on yours) against the full
diff of the branch. Fix the findings it confirms, or say in the pull request why
one was left, before you open the pull request.

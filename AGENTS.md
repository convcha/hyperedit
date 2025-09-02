# Repository Guidelines

## Project Structure & Module Organization
- `entrypoints/`: WXT extension entry points (`background.ts`, `content.ts`, `popup/`).
- `components/`: Reusable browser/popup utilities (e.g., `counter.ts`).
- `assets/`: Static assets referenced with the `@/` alias.
- `public/`: Public files such as icons bundled into the extension.
- `wxt.config.ts`: WXT configuration and manifest overrides.
- `tsconfig.json`: Extends WXT’s TS config in `./.wxt/`.

## Build, Test, and Development Commands
- `bun install`: Install dependencies.
- `bun dev`: Start WXT dev server with hot reload.
- `bun run dev:firefox`: Dev targeting Firefox.
- `bun run build`: Production build (Chromium/Chrome).
- `bun run build:firefox`: Production build for Firefox.
- `bun zip` / `bun run zip:firefox`: Create distributable zips.
- `bun run compile`: Type-check without emitting JS.

## Coding Style & Naming Conventions
- TypeScript, 2-space indentation, semicolons optional (follow file style).
- Naming: camelCase for variables/functions, PascalCase for types/classes, SCREAMING_SNAKE_CASE for constants.
- Files/dirs: kebab-case or lowercase (e.g., `entrypoints/popup/main.ts`).
- Imports: prefer `@/` alias for project-local modules (enabled by WXT).
- Keep content-script `matches` narrow and least-privilege permissions in config.

## Testing Guidelines
- No unit test framework yet. Use `bun run compile` and manual browser verification.
- If adding tests, prefer Vitest; name files `*.test.ts` and place next to sources or under `tests/`.
- Ensure background/content behavior is reproducible with clear steps in PRs.

## Commit & Pull Request Guidelines
- Commits: imperative mood (e.g., “add …”, “fix …”); small, focused changes. Conventional Commits (feat/fix/chore/docs) preferred.
- PRs: include summary, scope, linked issues, and reproduction steps; add screenshots/GIFs for popup/UI changes.
- CI/build: confirm `bun run build` succeeds; note any manifest or permission changes.

## Security & Configuration Tips
- Edit `wxt.config.ts` for manifest fields; avoid broad host permissions.
- Keep secrets out of the repo; prefer runtime or browser storage APIs.
- Limit `entrypoints/content.ts` `matches` to required origins; document why.

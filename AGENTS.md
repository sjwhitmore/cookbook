# AGENTS.md

## Cursor Cloud specific instructions

This is a multi-project cookbook repository (not a monorepo workspace). Each project under `sdk/` is fully independent with its own `package.json`, lockfile, and `node_modules`. There is no root-level workspace or shared dependency tree.

### Projects

| Project | Path | Runtime | Dev command |
|---------|------|---------|-------------|
| quickstart | `sdk/quickstart` | Node.js ≥ 22 | `pnpm dev` |
| app-builder | `sdk/app-builder` | Node.js ≥ 22 | `pnpm dev` (Next.js, port 3000) |
| agent-kanban | `sdk/agent-kanban` | Node.js ≥ 22 | `pnpm dev` (Next.js, port 3000) |
| coding-agent-cli | `sdk/coding-agent-cli` | Bun ≥ 1.3 | `bun run dev` |

### Lint / Typecheck / Build

- **app-builder** and **agent-kanban**: `pnpm lint` (ESLint 9 flat config)
- **quickstart** and **coding-agent-cli**: `pnpm typecheck` (no ESLint configured)
- **quickstart**: `pnpm build` produces `dist/` via tsc

### Key caveats

- All projects require a `CURSOR_API_KEY` environment variable to interact with the Cursor API at runtime. Without it the apps will load their UI but API calls will fail.
- **agent-kanban** has `pnpm.onlyBuiltDependencies: ["sqlite3"]` in its `package.json`. You may see "Ignored build scripts" warnings for `msw`, `sharp`, `unrs-resolver` during install — this is expected and non-blocking.
- **coding-agent-cli** requires **Bun** (not Node.js) because it uses `bun:ffi` for its TUI renderer. Bun is installed at `~/.bun/bin/bun`.
- To run multiple Next.js projects simultaneously, use `PORT=<number> pnpm dev` to avoid port conflicts (do NOT pass `-p` via `--` as Next.js interprets it as a project directory).
- No automated test suites exist in this repository; validation is done via lint, typecheck, and manual testing.

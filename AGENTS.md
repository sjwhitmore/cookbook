# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This repo is **Cursor Cookbook** — a collection of independent example apps demonstrating the Cursor SDK. Each project lives under `sdk/` with its own `package.json`, `pnpm-lock.yaml`, and `pnpm-workspace.yaml`. There is no shared workspace root; install dependencies separately in each project.

### Projects

| Project | Dir | Runtime | Dev command | Port |
|---------|-----|---------|-------------|------|
| Quickstart | `sdk/quickstart` | Node 22+ | `pnpm dev` | N/A (CLI) |
| App Builder | `sdk/app-builder` | Node 22+ | `pnpm dev` | 3000 |
| Agent Kanban | `sdk/agent-kanban` | Node 22+ | `pnpm dev` | 3001 |
| Coding Agent CLI | `sdk/coding-agent-cli` | Bun 1.3+ | `bun run dev` | N/A (TUI) |

### Lint / Typecheck / Build

- **app-builder**, **agent-kanban**: `pnpm lint` (ESLint), `pnpm build` (Next.js)
- **quickstart**, **coding-agent-cli**: `pnpm typecheck`, `pnpm build` (tsc)

### Key gotchas

- All SDK examples require `CURSOR_API_KEY` env var (format `crsr_...`). Without it, the web apps show an onboarding/API-key-entry screen but cannot make API calls.
- Each project is fully independent — there is no root-level `pnpm install` or workspace linking.
- The `agent-kanban` project has `pnpm.onlyBuiltDependencies: ["sqlite3"]` in package.json. On install you will see warnings about ignored build scripts for `msw`, `sharp`, `unrs-resolver` — these are non-blocking; the app works without those postinstall scripts.
- The `coding-agent-cli` requires **Bun** (not Node) as its runtime due to `bun:ffi` usage for OpenTUI's native renderer.
- When running multiple Next.js apps simultaneously, use different ports (e.g. `--port 3000` and `--port 3001`).

# Agents

## Cursor Cloud specific instructions

### Codebase overview

This is the **Cursor Cookbook** — a collection of four independent SDK example projects under `sdk/`. There is no root-level `package.json` or shared monorepo config; each project has its own `package.json`, `pnpm-lock.yaml`, and `pnpm-workspace.yaml`.

| Project | Path | Runtime | Dev command |
|---|---|---|---|
| SDK Quickstart | `sdk/quickstart` | Node.js ≥ 22 | `pnpm dev` |
| App Builder | `sdk/app-builder` | Node.js | `pnpm dev` (Next.js on port 3000) |
| Agent Kanban | `sdk/agent-kanban` | Node.js | `pnpm dev` (Next.js on port 3000) |
| Coding Agent CLI | `sdk/coding-agent-cli` | Bun ≥ 1.3 | `bun run dev` |

### Environment setup

- **Node.js** is available via nvm at `/home/ubuntu/.nvm`. Source it with:
  ```bash
  export NVM_DIR="/home/ubuntu/.nvm" && [ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
  ```
- **pnpm** is installed globally via nvm's Node. The projects pin `packageManager: pnpm@10.9.0` but the installed version (10.33.0) is compatible. You must set `pnpm config set manage-package-manager-versions false` to prevent pnpm from trying to download the exact pinned version (which fails if the npm registry is unreachable).
- **Bun** is required only for `coding-agent-cli`. It must be installed separately (not available via nvm).

### Lint / typecheck / build

- **Lint**: `sdk/app-builder` and `sdk/agent-kanban` have `pnpm lint` (ESLint).
- **Typecheck**: `sdk/quickstart` and `sdk/coding-agent-cli` have `pnpm typecheck` (tsc --noEmit).
- **Build**: All four projects have `pnpm build`.

### API key

All examples require `CURSOR_API_KEY` (obtain from https://cursor.com/dashboard/integrations). The Next.js apps prompt for it on first launch; the CLI tools read it from the environment.

### Known caveats

- The two Next.js apps (`app-builder` and `agent-kanban`) both default to port 3000. Run them on different ports if needed: `PORT=3001 pnpm dev`.
- No Docker, databases, caches, or external infrastructure required — all state is ephemeral or stored in local JSON files.

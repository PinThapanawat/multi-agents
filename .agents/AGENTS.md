# AGENTS.md — multi-agents project rules

## Project overview

This is the **multi-agent orchestrator-worker demo** written in pure TypeScript with no build step.
It calls real Agent CLIs as subprocesses and demonstrates four coordination patterns served over SSE.

Companion article: `docs/ai-commanding-ai.md`

---

## Key source files

| File | Purpose |
|------|---------|
| `src/agents.ts` | **Single source of truth** — agent map, CLI invocation, output parsers |
| `src/server.ts` | Zero-dep Node HTTP server, SSE streams, on-the-fly TS→JS transpilation |
| `src/orchestrate.ts` | CLI demo: plan → fan-out → synthesize |
| `src/send-to-each.ts` | CLI demo: send same prompt to each agent serially |
| `src/ansi.ts` | ANSI color helpers for CLI output |
| `public/app.ts` | Web mode 2 frontend (parallel fan-out) |
| `public/rpg.ts` | Web mode 3 frontend (isometric RPG routing) |
| `public/hive.ts` | Web mode 4 frontend (Claude Code self-delegation hive) |
| `.claude/agents/researcher.md` | Real Claude Code sub-agent used by hive mode |

---

## Agent crew

| Key | Persona | CLI | Role |
|-----|---------|-----|------|
| `athena` | 🦉 Athena | `claude` | **Orchestrator** — plans & synthesizes |
| `orion` | 🔭 Orion | `codex` | Worker — scout |
| `luna` | 🌙 Luna | `opencode` | Worker — analyst |
| `atlas` | 🗺️ Atlas | `agy` | Worker — researcher |

---

## Running the project

```bash
npm install          # first time only (installs tsx, typescript, @types/node)
npm run web          # start web server at http://localhost:4173
npm run typecheck    # type-check without building

# CLI demos (requires agent CLIs installed)
npm run send -- "your prompt"
npm run orchestrate -- "your prompt"

# Change port
PORT=5000 npm run web
```

**Demo mode (no CLIs needed):**
- `http://localhost:4173/?demo`
- `http://localhost:4173/rpg.html?demo`
- `http://localhost:4173/hive.html?demo`

---

## Critical rules for agents working in this repo

1. **Never run `/api/hive`, `/api/quest`, `npm run send`, or `npm run orchestrate` to "verify"** — these spawn real CLIs and spend API credits. Use `?demo` URLs for frontend verification instead.
2. **All CLI invocation logic lives in `src/agents.ts` only** — specifically in `buildCmd()`. Never assemble CLI argv elsewhere.
3. **No build step** — TypeScript is stripped at runtime by `tsx`. Do NOT add a build script or run `tsc` to emit JS.
4. **`tsconfig.json` is for the editor only** — it has `noEmit: true`. Never change this.
5. **Comments in English, user-facing strings in Thai** — this is a Thai-audience demo. Keep both conventions.
6. **Prefer top-level `await`** in entry scripts over `async function main() { … } main()`.
7. **File-purpose docs belong in `README.md`**, not in top-of-file comment blocks — keep source files lean.
8. **Only `claude` is strictly required** — missing CLIs (`codex`, `opencode`, `agy`) are skipped automatically via `resolveBin()`.

---

## Environment variables (no code edits needed)

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `4173` | Web server port |
| `AGENT_TIMEOUT_MS` | `180000` | Per-CLI subprocess timeout |
| `HIVE_ALLOWED_TOOLS` | `Task,Agent,WebSearch,WebFetch,Read,Grep,Glob` | Tools the hive's `claude -p` may use |
| `HIVE_CLAUDE_ARGS` | _(empty)_ | Extra args for hive `claude` call |
| `HIVE_TIMEOUT_MS` | `300000` | Hive subprocess timeout |
| `NO_COLOR` | _(unset)_ | Disables ANSI colors in CLI demos |

---

## Web modes

| Mode | Page | API Endpoint | Pattern |
|------|------|-------------|---------|
| 2 | `index.html` | `/api/run` | Parallel fan-out → all 3 workers → synthesize |
| 3 | `rpg.html` | `/api/quest` | Routing — Athena picks exactly 1 worker |
| 4 | `hive.html` | `/api/hive` | Self-delegation — one `claude -p` spawns its own sub-agents |

---

## Node.js compatibility note

The project uses `tsx` to run TypeScript on **Node.js 18+** (not just Node 23.6+).
The `tsToBrowserJs()` function in `src/server.ts` falls back to the `typescript` package for
transpiling frontend `.ts` files when `node:module.stripTypeScriptTypes` is unavailable.

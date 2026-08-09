---
name: multi-agent-demo
description: >
  Skills and patterns for working with the multi-agent orchestrator-worker TypeScript demo.
  Triggers on tasks involving: running the server, adding agents, modifying CLIs, editing web modes,
  debugging SSE streams, or changing orchestration patterns in this repo.
---

# Skill: multi-agent-demo

## Core architecture patterns

### 1. Adding or changing a CLI agent

All changes to how a CLI is invoked live **only** in [`src/agents.ts`](../../../src/agents.ts):

- Add a new entry to the `AGENTS` map (key, name, emoji, role, cli, model, color, tagline, cmd)
- Add a new case in `buildCmd(key, prompt)` to assemble the argv array
- Add a new parser function if needed (e.g. `parseMyAgent(stdout)`)
- Add a runner in `RUNNERS` map that calls `runCLI()` with your parser

**Never** assemble CLI argv outside of `buildCmd()`.

### 2. Running the web server

```bash
npm run web                  # Node.js 18+ via tsx
PORT=5000 npm run web        # custom port
```

The server auto-transpiles `public/*.ts` → `/*.js` on the fly via `tsToBrowserJs()`.
It uses `node:module.stripTypeScriptTypes` (Node 23.6+) or falls back to `typescript.transpileModule()`.

### 3. Safe frontend verification (no API spend)

Always test frontend changes with demo mode — no agent CLIs required:

```
http://localhost:4173/?demo
http://localhost:4173/rpg.html?demo
http://localhost:4173/hive.html?demo
```

The `?demo` query param drives the full UI choreography with canned data.

### 4. SSE event schema

All coordination patterns stream events via SSE. Events are JSON objects with a `type` field:

| `type` | When emitted | Key fields |
|--------|-------------|-----------|
| `run_start` | Job begins | `question`, `agents`, `workers`, `orchestrator` |
| `phase` | Phase changes | `phase`, `label` |
| `agent_status` | Agent state changes | `agent`, `status` (idle/thinking/done/error), `detail`, `elapsed` |
| `plan` | After Athena plans | `assign[]` (agent+task pairs), `cost` |
| `message` | Inter-agent comms | `from`, `to`, `kind` (plan/assign/finding/synthesis), `text` |
| `finding` | Worker returns result | `agent`, `text`, `elapsed`, `error?` |
| `synthesis` | Athena synthesizes | `text` |
| `cost` | Final cost summary | `plan`, `synthesis`, `total` |
| `done` | Job complete | — |
| `error` | Error occurred | `message` |

### 5. Hive mode specifics

Hive mode (`/api/hive`) spawns a **single** `claude -p … --output-format stream-json --verbose` process.
The NDJSON stream is parsed defensively (schema is undocumented). Key event mappings:

- `run_start` → stream starts
- `main_text` type → plan or synthesis text
- `Task`/`Agent` tool-use → `spawn` event (sub-agent delegated)
- `tool_result` → `subagent_result` event

Do **not** assume a canonical stream-json schema — the parser is deliberately tolerant.

### 6. Typecheck

```bash
npm run typecheck    # runs tsc --noEmit
```

No build, no emit. `tsconfig.json` has `noEmit: true` and is for editor IntelliSense only.

### 7. Conventions to follow

- **Comments in English**, user-facing string literals in **Thai**
- Use **top-level `await`** in entry scripts (not `main()` wrapper)
- File-purpose documentation belongs in **`README.md`**, not in file headers

## Common pitfalls

- **Port already in use**: Run `kill -9 $(lsof -t -i:4173)` or use `PORT=5000 npm run web`
- **CLI not found**: Missing CLIs are auto-skipped. Only `claude` is required for orchestrator mode.
- **`stripTypeScriptTypes` is not a function**: Upgrade to Node 23.6+ or rely on the `typescript` fallback already in `tsToBrowserJs()`
- **SSE connection drops**: Normal after `done` event — frontend handles reconnect gracefully

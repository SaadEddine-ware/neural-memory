<p align="center">
  <img src="./assets/neural-memory-banner.svg" alt="Neural Memory: MCP tools calling a Cloudflare Worker with D1 storage and Workers AI" width="100%">
</p>

<p align="center">
  <strong>Brain-inspired memory for opencode: hierarchy, similarity, goals, and retention.</strong>
</p>

<p align="center">
  <a href="https://www.typescriptlang.org/"><img alt="TypeScript" src="https://img.shields.io/badge/language-TypeScript-00ffcc?style=for-the-badge&labelColor=0d1117"></a>
  <a href="https://developers.cloudflare.com/workers/"><img alt="Cloudflare Workers" src="https://img.shields.io/badge/runtime-Workers-febc2e?style=for-the-badge&labelColor=0d1117"></a>
  <a href="https://developers.cloudflare.com/d1/"><img alt="D1" src="https://img.shields.io/badge/storage-D1-cba6f7?style=for-the-badge&labelColor=0d1117"></a>
  <a href="https://modelcontextprotocol.io/"><img alt="MCP SDK" src="https://img.shields.io/badge/protocol-MCP-ff2e88?style=for-the-badge&labelColor=0d1117"></a>
  <a href="package.json"><img alt="License ISC in package.json" src="https://img.shields.io/badge/license-ISC%20in%20package.json-8b949e?style=for-the-badge&labelColor=0d1117"></a>
</p>

<p align="center">
  <a href="#what-it-does">What it does</a> •
  <a href="#install">Install</a> •
  <a href="#usage">Usage</a> •
  <a href="#api-groups">API groups</a> •
  <a href="#behavior-notes">Behavior notes</a> •
  <a href="#troubleshooting">Troubleshooting</a> •
  <a href="#development">Development</a> •
  <a href="#license">License</a>
</p>

---

**neural-memory** is a TypeScript Cloudflare Worker that stores structured memories, goals, and sessions in D1, computes embeddings with Workers AI, and exposes both a REST API and a Model Context Protocol server. The repository description is "Brain-inspired AI memory system for opencode".

<p align="center">
  <img src="./assets/neural-memory-demo.svg" alt="Demo of MCP tools storing a memory, computing an embedding, recalling similar memories, and loading context" width="900">
</p>

<details>
<summary><strong>Text transcript</strong></summary>

```text
tool: memory_store
type=action  importance=8  session=auto-created

tool: memory_recall { query: "worker memory design" }
embedding: bge-base-en-v1.5  |  similarity: cosine
1. D1 schema design decision  score 0.91
2. Retention policy for tasks  score 0.78

tool: memory_context  -  formatted context ready for LLM
```

</details>

## What it does

- **Structured memory** — memories have a `type` of `subject`, `action`, `sub_action`, or `prompt_answer`, an importance from 1-10, optional parent links, and a session ID.
- **Goal hierarchy** — goals store `goal`, `sub_goal`, or `task` levels, status, embeddings, and parent-goal links.
- **Sessions and summaries** — sessions track token estimates, root subjects, and generated summaries.
- **Semantic retrieval** — Workers AI computes embeddings with `@cf/baai/bge-base-en-v1.5`; cosine similarity powers compare and context search endpoints.
- **Context loading** — header, full-context, drill-down, importance-based, and keyword-based loading helpers format context for an LLM.
- **Adaptive and retention logic** — user settings track similarity thresholds and confirmation counts; retention settings control per-type lifetimes and optional expired-memory cleanup.
- **MCP interface** — `mcp-server.mjs` exposes stdio tools so an MCP client can store and recall memory without calling REST endpoints directly.

## Why

Terminal agents need context that survives a single prompt window. This project keeps memory as typed, linked records instead of raw chat text, then layers retrieval on top so a client can load only the headers, a summary, or a focused drill-down.

## Install

Requirements: Node.js with npm, a Cloudflare account with Workers, D1, and Workers AI access, and Wrangler.

```bash
git clone https://github.com/SaadEddine-ware/neural-memory.git
cd neural-memory
npm install
```

`wrangler.jsonc` defines the Worker entry point `src/index.ts`, the D1 binding `DB` for database `neural-memory-db`, and the AI binding `AI`. It also contains a concrete `database_id`; review it before deploying to your own account.

## Usage

### Local Worker and database

```bash
npm run db:local
npm run dev
```

Useful scripts from `package.json`:

| Script | Action |
|---|---|
| `npm run dev` | Start Wrangler in local development mode |
| `npm run deploy` | Deploy the Worker with Wrangler |
| `npm run db:local` | Apply `src/schema.sql` to the local D1 database |
| `npm run db:remote` | Apply `src/schema.sql` to the remote D1 database |
| `npm run db:local:reset` | Drop and recreate the local tables in the schema |

Check the Worker:

```bash
curl http://localhost:8787/api/health
```

### MCP server

The runnable server is `mcp-server.mjs`; `mcp-server.ts` is the TypeScript source. Point your MCP client at it and set the API URL:

```bash
MEMORY_API_URL=http://localhost:8787 node mcp-server.mjs
```

Tools exposed by the server include `memory_store`, `memory_recall`, `memory_context`, `memory_headers`, `memory_goal_create`, `memory_goal_active`, `memory_goal_complete`, `memory_session_end`, `memory_session_create`, `memory_drill_down`, and `memory_list_sessions`. The server creates a session on first use.

### REST example

```bash
curl -X POST http://localhost:8787/api/sessions \
  -H 'Content-Type: application/json' \
  -d '{"summary":"Working session"}'

curl -X POST http://localhost:8787/api/memories \
  -H 'Content-Type: application/json' \
  -d '{"type":"action","content":"Use D1 for memory records","session_id":"<session-id>","importance":8}'
```

## API groups

| Group | Example routes |
|---|---|
| Memories | `POST /api/memories`, `/api/memories/session/:id`, `/api/memories/parent/:id`, `GET/PATCH/DELETE /api/memories/:id` |
| Goals | `POST /api/goals`, `/api/goals/infer`, `/api/goals/match`, `/api/goals/hierarchy`, `/api/goals/active` |
| Sessions | `POST/GET /api/sessions`, `GET/PATCH/DELETE /api/sessions/:id` |
| Context | `/api/context/compare`, `/api/context/detect`, `/api/context/confirm`, `/api/context/search` |
| Loading | `/api/load/headers`, `/api/load/context`, `/api/load/drill-down/*`, `/api/load/by-importance`, `/api/load/search` |
| Linking | `/api/link/linked`, `/api/link/thread`, `/api/link/session`, `/api/link/context` |
| Extraction | `/api/extract/keys`, `/api/extract/prompt`, `/api/extract/importance-prompt`, `/api/extract/auto` |
| Adaptive | `/api/adaptive/pattern`, `/api/adaptive/topics`, `/api/adaptive/stats`, `/api/settings` |
| Retention | `/api/retention/settings`, `/api/retention/expired`, `/api/retention/cleanup`, `/api/retention/age` |
| Summaries | `/api/summary/generate`, `/api/summary/update`, `/api/summary` |
| Health | `GET /api/health` |

## Behavior notes

- The Worker sends permissive CORS headers (`*` with common methods and `Content-Type`) and no authentication is implemented in `src/index.ts`. Put it behind an authenticated gateway before exposing it beyond local use.
- Embeddings are best-effort on memory creation: if `computeEmbedding` fails, the memory is still written with a null embedding.
- `db:local:reset` drops `memories`, `goals`, `sessions`, and `user_settings` before reapplying the schema.
- Retention settings include default lifetimes per memory type and an `auto_delete_expired` flag; cleanup is an explicit API call, not a scheduled job in this repository.
- There is no CI workflow checked in. `test.ts` is a manual HTTP smoke script that expects a running API at `http://localhost:8787` and needs a TypeScript-capable runner.
- The compiled-looking `dist/mcp-server.js` and root `mcp-server.mjs` are both present; the runnable MCP example above uses the root file.

## Troubleshooting

<details>
<summary><strong>Workers AI binding is required for embeddings</strong></summary>

`src/embedding.ts` throws this when the `AI` binding is missing. Confirm `wrangler.jsonc` includes `"ai": { "binding": "AI" }` and that your account has Workers AI enabled.

</details>

<details>
<summary><strong>D1 queries fail locally</strong></summary>

Run `npm run db:local` before `npm run dev`. Verify the `DB` binding name in `wrangler.jsonc` matches the queries in `src/`.

</details>

<details>
<summary><strong>MCP tools cannot reach the API</strong></summary>

Start the Worker first and set `MEMORY_API_URL` to the base URL. The default is `http://localhost:8787`.

</details>

<details>
<summary><strong>Retrieval returns weak matches</strong></summary>

Check `/api/settings` for `similarity_threshold` and the `keys`/`importance` fields on stored memories. The MCP store tool sends keywords under `keys.keywords`.

</details>

## Development

```text
src/index.ts          Worker router and request handlers
src/db/               D1 access for memories, goals, and sessions
src/embedding.ts      Workers AI embedding helpers
src/similarity.ts     cosine similarity helpers
src/loading.ts        context formatting and layered loading
src/linking.ts        memory threads and cross-session links
src/adaptive*.ts      user settings, patterns, topics, stats
src/retention.ts      retention settings and expired-memory queries
src/summarization.ts  session summaries
mcp-server.ts/.mjs    MCP stdio server source and runnable JS
test.ts               manual HTTP smoke script
```

Type-check with the local TypeScript dependency:

```bash
npx tsc --noEmit
```

There is no configured test runner or build script in `package.json`.

## License

No `LICENSE` file is checked in. `package.json` declares `"license": "ISC"`.

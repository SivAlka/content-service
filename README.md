# content-service

A small editorial content app: **Vue 3 + TypeScript** UI and an **Express + TypeScript** REST API.
Articles move through a review workflow (`draft → in_review → approved → scheduled/published → archived`),
keep a revision history, use optimistic concurrency, and can be scheduled for future publishing.

It is intentionally compact but non-trivial so it can be used as a base for **live coding / interview exercises**.
There is no auth, no database and no external services: everything runs locally and is open access.

```
content-service/
├── server/   Express API (TypeScript, zod, in-memory store, vitest + supertest)
├── web/      Vue 3 SPA (Vite, vue-router, vitest + @vue/test-utils)
└── e2e/      Playwright UI + API automation suite (page objects, fixtures, reference tests)
```

## Setup from scratch

Start here. Follow the steps **in order**. Each step says how to tell it worked before you move on.
Assume a clean machine: skip any step you have already done. Run commands in a terminal
(Terminal on macOS, PowerShell on Windows, any shell on Linux). If something fails, see
[Troubleshooting](#troubleshooting) at the bottom.

### Step 1 – Git

**Check:** `git --version` prints a version. If it is missing, install it from https://git-scm.com/downloads
(macOS: running `git` offers to install the command-line tools; Linux: `sudo apt install git` or your distro's equivalent).

### Step 2 – Node.js

**Check:** `node -v` prints **v20 or newer** (22 recommended, see `.nvmrc`).
Download the LTS installer from https://nodejs.org and run it, then **open a new terminal** and check again:

```bash
node -v      # v22.x.x (anything 20+ works)
```

(If you already use [nvm](https://github.com/nvm-sh/nvm), `nvm install 22 && nvm use 22` works as well.)

### Step 3 – Clone the repository

```bash
git clone https://github.com/SivAlka/content-service.git
cd content-service
```

**Check:** `ls` (macOS/Linux) or `dir` (Windows) shows `package.json`. All remaining commands are run from this `content-service` folder.

### Step 4 – pnpm

This project uses **pnpm** (not npm or yarn). Node ships with Corepack, which installs the exact pnpm version the
project pins in `package.json`, so there is nothing to download by hand:

```bash
corepack enable
pnpm -v      # 9.9.0 (the first run may ask to download pnpm: answer yes)
```

If `corepack enable` says permission denied, re-run it as administrator (`sudo corepack enable` on macOS/Linux, or an
administrator PowerShell on Windows). If `corepack` is not found (Node 25+ no longer bundles it), use
`npm install -g pnpm@9` instead.

### Step 5 – Install dependencies

```bash
pnpm install
```

This installs all three workspaces (`server`, `web`, `e2e`) and takes a minute or so. **Check:** it ends without errors.

### Step 6 – Playwright browser (one time)

```bash
pnpm --filter e2e install:browsers
```

**Check:** it finishes without errors (it downloads Chromium).

### Step 7 – Run the tests

```bash
pnpm test:e2e
```

Playwright starts its own copy of the app and runs the reference tests. You should see **2 passed**.

### Step 8 – Run the app

```bash
pnpm dev     # API on :3001 + UI on :5173 (hot reload for both)
```

Open **http://localhost:5173**. The API is at http://localhost:3001/api (the Vite dev server proxies `/api`).
Press `Ctrl+C` in the terminal to stop it. Stop it before running the e2e tests if you hit port errors.

The server seeds ~32 sample articles on every start. State is in memory and resets on restart.

## Other ways to run

```bash
pnpm build        # type-checks and builds web/dist and server/dist
pnpm start            # serves API + built UI together on http://localhost:3001
```

## Commands

| Command | What it does |
| --- | --- |
| `pnpm dev` | API (tsx watch) and UI (Vite) together |
| `pnpm test` | Runs server and web unit tests |
| `pnpm test:e2e` | Playwright suite (starts its own API on :3101 and UI on :5273) |
| `pnpm test:e2e:ui` | Same, in Playwright's interactive UI mode |
| `pnpm typecheck` | `tsc` for the server, `vue-tsc` for the web app |
| `pnpm build` | Production build of both |
| `pnpm --filter server dev` / `pnpm --filter web dev` | Run only one side |

## Configuration (optional)

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `3001` | API port |
| `SEED` | `true` | Set `false` to start with an empty store |
| `SCHEDULER_INTERVAL_MS` | `15000` | How often scheduled articles are checked for publishing |
| `VITE_API_TARGET` | `http://localhost:3001` | Where the Vite dev proxy sends `/api` |

## Test automation (Playwright)

Setup is covered in Steps 6–7 above. Once done:

```bash
pnpm test:e2e                                    # runs the api + ui projects headless
pnpm test:e2e:ui                                 # interactive mode (time-travel, locator picker)
pnpm --filter e2e exec playwright show-report    # open the last HTML report
```

- `e2e/playwright.config.ts` boots the API and UI itself on separate ports (3101 / 5273), so it never collides with `pnpm dev`.
  The scheduler polls every 1 s there, so scheduled articles publish almost immediately.
- All interactive elements carry a `data-testid`; prefer those (or roles/labels) over CSS selectors.
- **Test data**: `POST /api/test/reset` with `{ "seed": false }` (empty) or `{ "seed": true }` (~32 sample articles).
  Disable it with `ENABLE_TEST_ROUTES=false`. `e2e/support/api.ts` has helpers to create articles in a given status quickly via the API.
- `e2e/pages/` holds page objects, `e2e/support/fixtures.ts` the shared fixtures, and `e2e/tests/{ui,api}/` the specs
  (one reference test in each to show conventions).
- The app shares one in-memory store, so the suite runs with a single worker.

## Domain overview

**Article** fields: `id, title, slug, body, tags[], brand, author, status, version, publishAt, publishedAt, createdAt, updatedAt`.

**Workflow** (see `server/src/workflow.ts`):

```
draft ──► in_review ──► approved ──► published ──► archived
  ▲           │            │  ▲          ▲            │
  └───────────┴────────────┘  └─ scheduled ┘          └──► draft
```

Guards: moving into `in_review`, `approved`, `scheduled` or `published` requires a body of ≥ 20 words and at least one tag.
`scheduled` additionally requires `publishAt`. A background scheduler publishes scheduled articles once `publishAt` has passed.

**Optimistic concurrency**: every mutation requires an `If-Match: "<version>"` header. A stale version returns `409 conflict`
(with the current article in `error.details.current`); a missing header returns `428`.

## API reference

Base URL: `http://localhost:3001/api`. Errors share one shape: `{ "error": { "code", "message", "details?" } }`.

| Method & path | Description |
| --- | --- |
| `GET /health` | Liveness |
| `GET /stats` | Counts by status/brand and top tags |
| `GET /articles` | List. Query: `q, status, brand, tag, sort (updatedAt\|createdAt\|title\|relevance), order, page, pageSize (≤100)` |
| `POST /articles` | Create `{ title, body?, tags?, brand, author }` → `201` |
| `GET /articles/:id` | Fetch one (returns `ETag`) |
| `PATCH /articles/:id` | Update `title/body/tags`. Requires `If-Match` |
| `POST /articles/:id/transitions` | `{ "to": "<status>", "publishAt"?: ISO-8601 }`. Requires `If-Match`. `409` illegal move, `422` guard failed |
| `GET /articles/:id/revisions` | Revision history, newest first |
| `POST /articles/:id/revisions/:n/restore` | Restore revision `n` as a new revision. Requires `If-Match` |

Example:

```bash
curl -s localhost:3001/api/articles?q=index\&pageSize=3 | jq '.items[].title'

curl -s -X POST localhost:3001/api/articles -H 'content-type: application/json' \
  -d '{"title":"My first post","brand":"demo","author":"Me","tags":["intro"]}'

curl -s -X PATCH localhost:3001/api/articles/<id> -H 'content-type: application/json' \
  -H 'If-Match: "1"' -d '{"title":"Renamed"}'
```

## Code map

| Area | Files |
| --- | --- |
| Routes, validation, error mapping | `server/src/app.ts`, `schemas.ts`, `errors.ts` |
| Domain logic / persistence | `server/src/store.ts`, `workflow.ts`, `search.ts`, `slug.ts` |
| Background job | `server/src/scheduler.ts` |
| API tests | `server/test/*.test.ts` |
| Views | `web/src/views/` (dashboard, list, editor) |
| API client | `web/src/api/client.ts` |
| Composables / components | `web/src/composables/`, `web/src/components/` |

## Troubleshooting

### Setup problems

| Symptom | Fix |
| --- | --- |
| `pnpm: command not found` | Run step 4 (`corepack enable`), then open a new terminal. |
| `node -v` shows a version below 20 | Install Node 22 (step 2) and open a new terminal. |
| Playwright says the browser is not installed | Run step 6. |
| `EADDRINUSE` / port already in use | Stop the other process, or set `PORT=3002` and `VITE_API_TARGET=http://localhost:3002`. |
| Install errors about the registry or network | You need access to the npm registry (https://registry.npmjs.org). Check any VPN/proxy settings. |

### Running problems

- **Port in use**: set `PORT=3002` and `VITE_API_TARGET=http://localhost:3002`.
- **Blank list / network errors in the UI**: make sure the API is running (`curl localhost:3001/api/health`).
- **Data disappeared**: the store is in memory by design; restart re-seeds it.

# AGENTS.md

Quick orientation for AI/code agents working in this repo. Verify by reading
the referenced file before acting.

## Project shape

pnpm **workspaces monorepo** (not independent npm projects). The root
`package.json` defines orchestration scripts and `pnpm-workspace.yaml`
declares the two workspace folders.

| Folder | Stack | Entry | Port |
|---|---|---|---|
| `Back_Blog/` | Node + Express + MongoDB (Mongoose) | `app.js` → `configs/server.js` | `3000` |
| `Front_Blog/` | React 18 + Vite + TailwindCSS | `src/main.jsx` → `App.jsx` | `5173` |

Workspace package names: `backend` (`Back_Blog/package.json`) and
`frontend` (`Front_Blog/package.json`). Use them with
`pnpm --filter <name> ...`.

API base path used by both: `/blog/v1`
(see `Back_Blog/configs/server.js:17-18`).

## Package manager

- **pnpm v10** is pinned via `"packageManager": "pnpm@10.28.1"` in the root
  `package.json`. Use `corepack` to install it; do not run `npm install` /
  `yarn` — they will create conflicting `node_modules/`.
- `node_modules/` is **isolated** per workspace (pnpm default). Shared
  dependencies live in the root `node_modules/.pnpm/` store.
- `concurrently` is a root devDependency used to orchestrate both services
  in one terminal (see `pnpm dev`).
- `Back_Blog/` uses `nodemon` from devDependencies — the workspace
  `node_modules/.bin/nodemon` is **not** on `PATH` from the repo root; run
  via `pnpm dev:back` or `pnpm --filter backend run dev`.

## Commands

All commands run from the repo root unless noted.

| Goal | Command |
|---|---|
| Install everything (run once) | `pnpm install` |
| **Start backend + frontend in one terminal** | `pnpm dev` |
| Backend only (with hot reload) | `pnpm dev:back` (or `pnpm --filter backend run dev`) |
| Frontend only | `pnpm dev:front` (or `pnpm --filter frontend run dev`) |
| Backend in production mode | `pnpm start` (or `pnpm --filter backend run start`) |
| Frontend build | `pnpm build` (output: `Front_Blog/dist/`) |
| Frontend preview after build | `pnpm preview` |
| Lint the frontend | `pnpm lint` (eslint, `--max-warnings 0`) |
| Clean all `node_modules/` and `dist/` | `pnpm clean` |

`pnpm dev` runs both services through `concurrently` with `[backend]` /
`frontend` prefixes and `--kill-others-on-fail`. Backend listens on
`http://localhost:3000`, frontend on `http://localhost:5173` (Vite will
auto-pick the next free port if 5173 is busy). One `Ctrl+C` stops both.

**There is no test suite.** `npm test` in `Back_Blog/` is a placeholder
(`echo "Error: no test specified" && exit 1`).

## Required services

- **MongoDB** must be reachable at the URI in `Back_Blog/.env`
  (`MONGODB_CNN`). Local default: `mongodb://localhost:27017/blog`. The
  backend logs `MongoDB | connected to database` on success.
- `Back_Blog/.env` is loaded by `dotenv` at the top of `Back_Blog/app.js`
  **before** the `Server` import. Do not reorder the `config()` call.
- `Front_Blog/.env` defines `VITE_API_URL` but the value is **not** read
  anywhere; the API URL is hardcoded in `src/services/api.js:4`.

## API surface

- `GET    /blog/v1/projects`         — list active projects (`state: true`)
- `GET    /blog/v1/projects/:id`     — get one project
- `POST   /blog/v1/projects`         — create (requires `title`,
  `description`, `code`, `course`)
- `PUT    /blog/v1/projects/:id`     — partial update
- `DELETE /blog/v1/projects/:id`     — **soft delete** (sets `state: false`)
- `POST   /blog/v1/comments`         — create (requires `content`,
  `projectID`, `authorName`)
- `GET    /blog/v1/comments/:projectId` — list active comments for a project

There is **no auth** and no user model. Any client can create/edit/delete.

## Frontend ↔ Backend wiring

`Front_Blog/src/services/api.js` defines the axios client. The base URL is
**hardcoded** to `http://localhost:3000/blog/v1` and is **not** read from
`VITE_API_URL`. If you change the backend port, update `api.js:4` directly.

Vite env vars must be prefixed with `VITE_` to be exposed to the client
(`VITE_API_URL` already qualifies, but see above — it isn't actually used).

State flow: `pages/` → `hooks/` (`useProject.jsx`, `useComments.jsx`) →
`services/api.js` → backend.

## File quirks (do not "fix" without checking)

- `Back_Blog/src/middlewares/uploadImage .js` — **note the trailing space**
  in the filename. The import in `src/routes/project.routes.js:4` matches
  it. Renaming requires updating the import.
- `Back_Blog/index.html` is a leftover demo (Tailwind 2 CDN sidebar). It is
  **not** served by Express. Don't be confused into thinking it's the app
  entry.
- `Front_Blog/src/components/ModelAdd.jsx` is a stub returning `<>...</>`.
  The actual create flow is at `/add` (`src/pages/CreateProject.jsx`).
- `Front_Blog/src/services/index.js` is effectively empty.
- `Back_Blog/src/middlewares/uploadImage` is **not** wired into any route
  (the frontend sends the image as a base64 string in JSON, never as
  multipart). The middleware is dead code in the current setup.
- `Back_Blog/src/helpers/validateComments.js` exports `commentExistById`,
  imported in `src/routes/comment.routes.js:6` but **never used** in that
  file. Safe to remove the import if cleaning up.
- `Back_Blog/configs/server.js` registers both `bodyParser.json()` and
  `express.json()`. Redundant but not harmful.

## Styling notes

- Frontend uses Tailwind 3 via PostCSS (no CDN in production).
- `tailwind.config.js` uses `import bgPatterns from 'tailwindcss-bg-patterns'`
  (ESM). Do not revert to `require()` — with `"type": "module"` in
  `Front_Blog/package.json` and Node ≥ 22, `require` here throws.
- `tailwindcss-bg-patterns` is the only Tailwind plugin in use.

## Data model

- `Project`: `title`, `image?`, `description`, `code`, `course`,
  `authorName` (default `"Elmer Santos"`), `createdAt`, `state`.
  `authorName` is **not** collected by `CreateProject.jsx`, so every
  project in the DB is currently authored by `"Elmer Santos"`.
- `Comment`: `content`, `projectID` (ref `Project`), `authorName`,
  `createdAt`, `state`.

## Soft delete convention

Both collections use `state: Boolean` for soft delete. Listing endpoints
filter on `state: true`. There is no purge endpoint and no delete endpoint
for comments.

## Security / middleware

- `helmet`, `cors()` (open to all origins), `morgan("dev")` are active.
- `express-rate-limit` is **installed but not applied** to any route.
- `multiparty` is deprecated upstream; flagged for replacement.

## Debug noise

There are 14 `console.log` calls left in `Front_Blog/src/**` (notably
`Home.jsx:16`, `useProject.jsx:35-49`, `useComments.jsx:12`).

## Known lint failures (pre-existing)

`pnpm lint` currently reports **45 errors and 3 warnings**, all in
`Front_Blog/src/**`. Categories: unused imports (esp. `React` — no longer
needed with the new JSX transform), missing `prop-types`, and
`react-hooks/exhaustive-deps`. These are pre-existing and unrelated to the
pnpm migration. Fixing them is a separate cleanup task.

## .env hygiene

- `Back_Blog/.gitignore` was extended to ignore `.env`, `*.log`, `dist/`,
  and `uploads/`. **The original gitignore only had `/node_modules`**, so
  before this change `.env` was at risk of being committed. Double-check
  `git status` before any commit.
- `Front_Blog/.gitignore` covers `*.local` and standard files.

## What this repo does NOT have

- No test suite (placeholder only).
- No TypeScript (frontend is `.jsx`, backend is `.js` with `"type": "module"`).
- No CI (no `.github/`).
- No pre-commit hooks (no `.husky/`, no `lint-staged`).
- No authentication / authorization.
- No file-upload endpoint actually wired up (middleware exists, route doesn't).

## When in doubt

- Backend conventions live in `Back_Blog/configs/server.js` and the
  `models/`, `controllers/`, `routes/`, `middlewares/`, `helpers/`
  folders under `Back_Blog/src/`.
- Prefer the executable source (config files, route definitions) over the
  READMEs. `Back_Blog/README.md` is just the literal string `# blog`; the
  workspace `README.md` at the root is the authoritative entry point.

## Docker

Production-oriented containerization. Two services orchestrated by
`docker-compose.yml`: `backend` (API) and `frontend` (nginx serving the
Vite build). MongoDB is **external** — connect via MongoDB Atlas (or any
other reachable URI).

### Build context is the repo root

The Dockerfiles live in `Back_Blog/Dockerfile` and `Front_Blog/Dockerfile`,
but the **build context is `.` (the repo root)**, because
`pnpm-lock.yaml` and `pnpm-workspace.yaml` live at the root, not inside
each workspace. The compose file uses:

```yaml
build:
  context: .
  dockerfile: Back_Blog/Dockerfile   # or Front_Blog/Dockerfile
```

If you change a Dockerfile, **do not move it next to the source** without
also adjusting `context:` and the `COPY` paths that reference root files.

### Frontend is pre-built on the host

`Front_Blog/Dockerfile` is a **single-stage nginx image** that copies
`Front_Blog/dist/` into the container. It does **not** run `pnpm install`
or `vite build` inside Docker — pnpm 10 on Windows hosts creates absolute
symlinks that the Linux container cannot resolve.

**Always build the frontend locally before `docker compose build`:**

```sh
pnpm --filter frontend run build
docker compose build
```

The backend Dockerfile runs `pnpm install` inside Docker (it works because
the backend is started with `node app.js`, not a CLI binary that needs
symlink resolution).

### Commands

All from the repo root.

| Goal | Command |
|---|---|
| Build all images | `pnpm --filter frontend run build && docker compose build` |
| Start everything in background | `docker compose up -d` |
| Watch logs | `docker compose logs -f` |
| Healthcheck status | `docker compose ps` |
| Stop everything | `docker compose down` |
| Rebuild one service | `docker compose build backend` |
| Open a shell in a service | `docker compose exec backend sh` |

### Services

- **`backend`** — `node:22-alpine`, runs `node app.js` as non-root `node`
  user, exposes port `3000` to the host. Connects to an **external**
  MongoDB via `MONGODB_CNN` from `Back_Blog/.env`.
- **`frontend`** — `nginx:1.27-alpine` serving `Front_Blog/dist/`, port
  `80` of the container mapped to host `:5173`, depends on `backend`
  healthy.

### Environment variables

- Backend reads `Back_Blog/.env` via `env_file:` in compose. Set
  `MONGODB_CNN` to your Atlas URI (or any external Mongo). Example:

  ```env
  PORT=3000
  MONGODB_CNN=mongodb+srv://<user>:<password>@<cluster>.mongodb.net/blog?retryWrites=true&w=majority
  ```

  The same `.env` is used for local dev — just point it at Atlas too if
  you don't run a local Mongo.
- The compose `environment:` block sets `PORT` and `NODE_ENV` (these
  always apply, regardless of `.env`).
- Frontend's `VITE_API_URL` is a **build-time** variable. Locally: set
  in `Front_Blog/.env`. The Docker image is built from a pre-built
  `dist/` so the runtime URL is whatever was used during the local
  `pnpm --filter frontend run build`. The compose file does **not**
  currently inject this for Docker; the pre-built bundle uses whatever
  was set at build time on the host.
- `.env.example` files document required vars without secrets.

### Files added for Docker

- `Back_Blog/Dockerfile`, `Front_Blog/Dockerfile`
- `Front_Blog/nginx.conf`
- `.dockerignore`, `Back_Blog/.dockerignore`, `Front_Blog/.dockerignore`
- `docker-compose.yml` (root)
- `Back_Blog/.env.example`, `Front_Blog/.env.example`

### Code change for Docker

`Front_Blog/src/services/api.js:4` reads
`import.meta.env.VITE_API_URL || 'http://localhost:3000/blog/v1'`.
- Without Docker: uses the fallback (unchanged behavior).
- In Docker: `VITE_API_URL` is read at the local build time and baked
  into the bundle. To point it at the Docker backend, set
  `VITE_API_URL=http://localhost:3000/blog/v1` in `Front_Blog/.env`
  before running `pnpm --filter frontend run build` (the host browser
  reaches the backend on host port 3000).

### Switching from Atlas back to a local Mongo

Add a `mongo` service back to `docker-compose.yml`, recreate the
`mongo-data` named volume, and either set `MONGODB_CNN` to
`mongodb://mongo:27017/<db>` in `Back_Blog/.env` (works in both Docker
and local dev) or re-add the `environment.MONGODB_CNN` override in the
`backend` service block.

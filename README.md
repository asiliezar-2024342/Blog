# Blog2

Fullstack blog monorepo: a React + Vite frontend and an Express + MongoDB
backend, published as pnpm workspaces.

## Requirements

- Node.js >= 18 (tested on 24.x)
- pnpm >= 8 (this repo pins `pnpm@10.28.1` via `packageManager` in
  `package.json`)
- MongoDB running locally on `mongodb://localhost:27017/blog` (or change
  `MONGODB_CNN` in `Back_Blog/.env`)

Enable pnpm with corepack if it isn't on `PATH`:

```sh
corepack enable
corepack prepare pnpm@10.28.1 --activate
```

## Install

From the repo root, a single command installs both packages:

```sh
pnpm install
```

This generates the shared `pnpm-lock.yaml` at the root and isolated
`node_modules/` per workspace.

## Run

All commands run from the repo root.

| Goal | Command |
|---|---|
| Start backend + frontend together (single command) | `pnpm dev` |
| Backend only (with hot reload) | `pnpm dev:back` |
| Frontend only (Vite dev server) | `pnpm dev:front` |
| Backend in production mode | `pnpm start` |
| Frontend production build | `pnpm build` |
| Frontend preview after build | `pnpm preview` |
| Lint the frontend | `pnpm lint` |
| Clean all `node_modules/` and `dist/` | `pnpm clean` |

`pnpm dev` is powered by [`concurrently`](https://github.com/open-cli-tools/concurrently)
(prefixed output: `[backend]` / `[frontend]`, color-coded). It runs the
backend on `http://localhost:3000` and the frontend on
`http://localhost:5173` in parallel, and kills the other process if one
fails. Press `Ctrl+C` once to stop both.

Per-workspace scripts (e.g. `pnpm --filter backend run start`) also work.

## Environment

- `Back_Blog/.env` — `PORT`, `MONGODB_CNN`
- `Front_Blog/.env` — `VITE_API_URL` (read by `src/services/api.js`,
  overridable at build time in Docker)

## Layout

```
Back_Blog/    Express + Mongoose API (port 3000)
Front_Blog/   React + Vite + Tailwind SPA (port 5173)
```

API base path: `/blog/v1` (see `Back_Blog/configs/server.js`).

## Docker

Production-ready containerization for the stack (backend + frontend).
MongoDB is **not** included — point `Back_Blog/.env` at MongoDB Atlas (or
any external Mongo URI).

```sh
# 1. Set the Atlas connection in Back_Blog/.env
#    MONGODB_CNN=mongodb+srv://<user>:<pass>@<cluster>.mongodb.net/blog?retryWrites=true&w=majority

# 2. Build the frontend bundle locally (the frontend image is just nginx
#    + the pre-built dist/, not a full pnpm-in-docker build).
pnpm --filter frontend run build

# 3. Build all images and start the stack.
docker compose build
docker compose up -d

# 4. Check status.
docker compose ps         # healthcheck status
docker compose logs -f    # stream logs
```

After `up -d`:

- Frontend: <http://localhost:5173>
- Backend: <http://localhost:3000/blog/v1/projects>

The Dockerfiles use the **repo root as build context** because
`pnpm-lock.yaml` lives there. The backend reads `MONGODB_CNN` from
`Back_Blog/.env` via `env_file:` in compose — a single source of truth
for both local dev and Docker.

> The frontend image does **not** run `pnpm install` inside Docker —
> pnpm 10 on Windows hosts creates absolute symlinks that the Linux
> container cannot resolve. The local `pnpm --filter frontend run build`
> step emits `Front_Blog/dist/`, which the Dockerfile copies into nginx.

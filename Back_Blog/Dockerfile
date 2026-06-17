# syntax=docker/dockerfile:1.7
FROM node:22-alpine

ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"
RUN corepack enable

WORKDIR /app

# Workspace root files (the lockfile lives at the repo root, not in this folder)
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml .npmrc ./
COPY Back_Blog/package.json ./Back_Blog/
COPY Front_Blog/package.json ./Front_Blog/

RUN pnpm install --frozen-lockfile --config.node-linker=hoisted --filter backend...

COPY Back_Blog/ ./Back_Blog/

WORKDIR /app/Back_Blog
USER node
ENV NODE_ENV=production
EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
  CMD wget -qO- http://localhost:3000/blog/v1/projects || exit 1

CMD ["node", "app.js"]

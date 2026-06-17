# syntax=docker/dockerfile:1.7
# The Vite build is run on the host (via `pnpm --filter frontend run build`)
# so the runtime image stays tiny and avoids pnpm-symlink quirks in Docker.
# Expected build context: repo root (so Front_Blog/dist is at ./Front_Blog/dist).

FROM nginx:1.27-alpine

COPY Front_Blog/nginx.conf /etc/nginx/conf.d/default.conf
COPY Front_Blog/dist /usr/share/nginx/html

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget -qO- http://127.0.0.1/ || exit 1

CMD ["nginx", "-g", "daemon off;"]

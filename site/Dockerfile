# The landing site: built with Vite from the repo (README, changelog, examples, demo videos and the
# library itself), then served as static files by Caddy. Build context: the repo root.
FROM node:24-alpine AS build
WORKDIR /repo
# This layer stays cached until the dependencies change. Scripts are skipped because `prepare`
# builds the library, and its sources aren't copied yet.
COPY package.json package-lock.json ./
RUN npm ci --ignore-scripts
COPY . .
RUN npm run site:build

FROM caddy:2-alpine
COPY site/Caddyfile /etc/caddy/Caddyfile
COPY --from=build /repo/site/dist /srv

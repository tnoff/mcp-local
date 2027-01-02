# Upstream (github.com/Coderrob/backstage-mcp-server) ships no Dockerfile or
# published image, so this builds it from source. The pin below is tracked by
# the git-refs customManager in renovate.json -- same shape as the
# terraform-modules pin the infra fleet already uses -- so Renovate opens a
# PR when upstream main moves, rather than this silently going stale.
FROM node:26-slim@sha256:a74d637856659a6f5bb7e8e815a0c9c0be1901711ae0d0279c1e8a53e8d0c27e AS builder
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends git ca-certificates \
    && rm -rf /var/lib/apt/lists/*
ARG BACKSTAGE_MCP_SERVER_REF=6b3a7e9e49767395b80b9752409ac78c7357f3d7
RUN git clone https://github.com/Coderrob/backstage-mcp-server.git . \
    && git checkout "${BACKSTAGE_MCP_SERVER_REF}"
# Node 25+ no longer bundles corepack, so install it before enabling.
RUN npm install -g corepack && corepack enable && corepack yarn install --immutable
RUN corepack yarn build

# Dependencies stay external to the rollup bundle (see rollup.config.js
# upstream), so the runtime stage needs node_modules, not just dist/.
FROM node:26-slim@sha256:a74d637856659a6f5bb7e8e815a0c9c0be1901711ae0d0279c1e8a53e8d0c27e AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/package.json ./package.json
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
ENTRYPOINT ["node", "dist/cli.cjs"]

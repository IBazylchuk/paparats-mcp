# ── Build stage ────────────────────────────────────────────────────────────
ARG NODE_VERSION=24
FROM node:${NODE_VERSION}-alpine AS builder

WORKDIR /app

# Install build dependencies for better-sqlite3 native module
RUN apk add --no-cache python3 make g++

# Enable Corepack for Yarn 4
RUN corepack enable

# Copy dependency files first (rarely change -> better layer caching)
COPY package.json yarn.lock .yarnrc.yml ./
COPY tsconfig.base.json ./
COPY packages/shared/package.json packages/shared/
COPY packages/server/package.json packages/server/
COPY packages/indexer/package.json packages/indexer/
# packages/cli and packages/bench required for yarn workspaces resolution (root has "packages/*")
COPY packages/cli/package.json packages/cli/
COPY packages/bench/package.json packages/bench/

# Install all dependencies (including dev)
RUN yarn install --immutable

# Copy source code (changes frequently)
COPY packages/shared/src packages/shared/src
COPY packages/shared/tsconfig.json packages/shared/
COPY packages/server/src packages/server/src
COPY packages/server/tsconfig.json packages/server/
COPY packages/indexer/src packages/indexer/src
COPY packages/indexer/tsconfig.json packages/indexer/

# Build TypeScript (shared first, server second, indexer last)
RUN yarn workspace @paparats/shared build && \
    yarn workspace @paparats/server build && \
    yarn workspace @paparats/indexer build

# Prune devDependencies
RUN yarn workspaces focus --production @paparats/shared @paparats/server @paparats/indexer && yarn cache clean --all

# ── Production stage ───────────────────────────────────────────────────────
ARG NODE_VERSION=24
FROM node:${NODE_VERSION}-alpine

WORKDIR /app

# Create non-root user and install git (required for cloning repos) and tini.
# Git detaches auto-maintenance after a fetch; the detached process outlives its
# parent and goes to PID 1. Node never reaps such orphans, so as PID 1 it kept
# them as zombies until the container's task limit refused every fork.
# Maintenance stays in the foreground (git waits for it, Node reaps git), and
# tini reaps whatever is orphaned anyway. -s: also when Docker's own init
# (`init: true`) is PID 1 and tini is not.
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001 -h /home/nodejs && \
    apk add --no-cache git tini && \
    git config --system gc.autoDetach false && \
    git config --system maintenance.autoDetach false

# Create data directories
RUN mkdir -p /data/repos && chown -R nodejs:nodejs /data

# Copy only built artifacts and production dependencies
COPY --from=builder --chown=nodejs:nodejs /app/package.json ./
COPY --from=builder --chown=nodejs:nodejs /app/packages/shared/package.json packages/shared/
COPY --from=builder --chown=nodejs:nodejs /app/packages/shared/dist packages/shared/dist
COPY --from=builder --chown=nodejs:nodejs /app/packages/server/package.json packages/server/
COPY --from=builder --chown=nodejs:nodejs /app/packages/server/dist packages/server/dist
COPY --chown=nodejs:nodejs packages/server/grammars packages/server/grammars
COPY --from=builder --chown=nodejs:nodejs /app/packages/indexer/package.json packages/indexer/
COPY --from=builder --chown=nodejs:nodejs /app/packages/indexer/dist packages/indexer/dist
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules

USER nodejs

EXPOSE 9877

ENV NODE_ENV=production
ENV PORT=9877
ENV REPOS_DIR=/data/repos

HEALTHCHECK --interval=30s --timeout=3s --start-period=30s --retries=3 \
  CMD node -e "require('http').get('http://localhost:' + (process.env.PORT || 9877) + '/health', (r) => { process.exit(r.statusCode === 200 ? 0 : 1); }).on('error', () => process.exit(1));"

LABEL org.opencontainers.image.title="paparats-indexer"
LABEL org.opencontainers.image.description="Automated repo indexer for Paparats MCP — clones repos and indexes them on a schedule"
LABEL org.opencontainers.image.source="https://github.com/IBazylchuk/paparats-mcp"

ENTRYPOINT ["/sbin/tini", "-s", "--"]
CMD ["node", "packages/indexer/dist/index.js"]

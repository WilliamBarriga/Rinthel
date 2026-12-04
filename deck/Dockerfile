# pi requires Node >= 22.19
FROM node:22-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
COPY shared/canvas-catalog/package.json shared/canvas-catalog/
COPY server/package.json server/
COPY web/package.json web/
# No install scripts: `npm ci` otherwise runs node-gyp on better-sqlite3, which fails without a
# Python in this image. Its prebuilt binary comes in the package, so nothing is left to compile.
RUN npm ci --ignore-scripts
COPY shared shared
COPY server server
COPY web web
RUN npm run build

# The server's runtime dependencies only (better-sqlite3 ships a prebuilt binary for this Node),
# pi's SDK among them: every Session runs pi in this process.
FROM node:22-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
COPY shared/canvas-catalog/package.json shared/canvas-catalog/
COPY server/package.json server/
COPY web/package.json web/
RUN npm ci --omit=dev -w @deck/server --ignore-scripts

FROM node:22-slim
WORKDIR /app
COPY --from=deps /app/node_modules node_modules
COPY --from=deps /app/package.json package.json
COPY server/package.json server/
# What npm could not hoist to the root (the server's own major of a package the web also uses).
COPY --from=deps /app/server/node_modules server/node_modules
# The server's workspace dependencies: the canvas catalog (linked from node_modules) and the shared rules it imports built.
COPY shared/canvas-catalog/package.json shared/canvas-catalog/
COPY --from=build /app/shared/canvas-catalog/dist shared/canvas-catalog/dist
COPY --from=build /app/shared/dist shared/dist
COPY --from=build /app/server/dist server/dist
COPY --from=build /app/web/dist web/dist
# The skills Deck ships: every admin Session loads them from here (read-only), next to the
# agentDir's on the volume. Extras are pi packages an admin installs through /api/packages.
COPY skills skills

# HOME lives on the data volume, so pi's agentDir (~/.pi/agent) and its packages
# survive image rebuilds. /data/bin is on PATH: a CLI dropped there survives a
# rebuild, unlike one installed into the image filesystem. pi's own CLI comes
# with its SDK (node_modules/.bin/pi), for installing packages into the agentDir.
ENV PATH=/data/bin:/app/node_modules/.bin:$PATH
ENV NODE_ENV=production \
    PORT=4100 \
    DATA_DIR=/data \
    HOME=/data/home
RUN mkdir -p /data/home /data/bin && chmod 777 /data /data/home /data/bin
EXPOSE 4100
VOLUME /data
CMD ["node", "server/dist/index.js"]

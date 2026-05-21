# syntax=docker/dockerfile:1

# ---- Dependencies Stage ----
# Install only production dependencies.
FROM node:26.2.0-alpine3.23 AS dependencies
WORKDIR /app
ENV NODE_ENV=production

# Install Python and build tools required for native modules like bcrypt.
# Ignore Hadolint DL3018 "Pin versions in apk add" (e.g. python3=3.12.13-r0)
# since it causes build failures in Alpine as old packages are dropped.
# To find the versions to pin run:
#   docker run --rm node:24.14.1-alpine3.23 sh -c "apk update && apk list python3 make g++"
# hadolint ignore=DL3018
RUN apk add --no-cache python3 make g++

COPY package.json package-lock.json ./
RUN npm ci --only=production --no-fund --no-audit


# ---- Build Stage ----
# Build the TypeScript source code into JavaScript. Requires devDependencies.
FROM node:26.2.0-alpine3.23 AS build
WORKDIR /app
# NODE_ENV is not set to 'production' in this stage because we need
# to install devDependencies to build the application (we need tsc).

# Install Python and build tools required for native modules like bcrypt.
# hadolint ignore=DL3018
RUN apk add --no-cache python3 make g++

COPY package.json package-lock.json ./
RUN npm ci --no-fund --no-audit

COPY src ./src
COPY tsconfig.json ./
RUN npm run build


# ---- Production Stage ----
FROM node:26.2.0-alpine3.23
WORKDIR /app
ENV NODE_ENV=production

# Download AWS RDS CA bundle.
# ADD for remote URLs creates files with 600 permissions owned by root,
# we need to chmod 644 to make it readable by the application user, otherwise
# we get error "EACCES: permission denied, open '/app/rds-global-bundle.pem'"
ADD https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem /app/rds-global-bundle.pem
RUN chmod 644 /app/rds-global-bundle.pem

COPY --from=dependencies /app/node_modules ./node_modules
COPY --from=build /app/build ./build
COPY migrations ./migrations

EXPOSE 5000

CMD ["node", "build/index.js"]

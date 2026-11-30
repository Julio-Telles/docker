# NestJS in Docker

A small NestJS 11 API packaged as a production Docker image: a multi-stage build on Node 24 (Alpine) that ships only the compiled app and its production dependencies, and runs as a non-root user.

Its one endpoint returns the environment the app runs in (`NODE_ENV`), which shows the container's configuration reaching the app through `@nestjs/config`.

## What it shows

- **Multi-stage Dockerfile:** `npm ci` and the TypeScript build run in a build stage; the runtime image gets only `dist/`, the production `node_modules` and `package.json`.
- **Smaller, safer image:** Alpine base, dev dependencies pruned, and the app runs as the `node` user instead of root.
- **Configuration from the environment:** `ConfigModule.forRoot()` reads environment variables; no `.env` file is baked into the image (`.dockerignore` excludes `.env*`).
- **Tests:** a Jest unit test for the controller and a Supertest end-to-end test for `GET /`.

## Run with Docker

```bash
docker build -t nestjs-docker .
docker run --rm -p 3000:3000 nestjs-docker
curl http://localhost:3000   # → production
```

Settings are passed at run time, for example `docker run --rm -p 3000:3000 -e NODE_ENV=staging nestjs-docker`.

## Run locally

```bash
npm ci
npm run start:dev   # watch mode on http://localhost:3000
```

## Tests

```bash
npm test            # unit test
npm run test:e2e    # end-to-end test of GET /
npm run lint        # ESLint 9 + Prettier
```

`npm audit` reports no known vulnerabilities; `overrides` in `package.json` pins patched `glob` and `minimatch` releases for the build and test tools.

## Stack

NestJS 11 · TypeScript · @nestjs/config · Jest · Supertest · ESLint 9 · Docker (Node 24 Alpine)

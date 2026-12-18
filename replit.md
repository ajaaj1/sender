# Danewbreed Sender Pro

Email/SMS campaign dashboard with contact lists, sender integrations, delivery history, and scheduled campaigns.

## Project map

- `artifacts/danewbreed-sender` — React/Vite dashboard; produces static files in `dist/public`.
- `artifacts/api-server` — Express API and campaign scheduler; produces `dist/index.mjs`.
- `lib/db/src/schema/sender.ts` — PostgreSQL tables and Drizzle schemas.
- `lib/api-spec` and `lib/api-client-react` — API specification and generated frontend client.
- `artifacts/mockup-sandbox` — separate mockup; not needed to deploy the sender.

## Requirements and configuration

- Node.js 24 and pnpm.
- PostgreSQL database. Set `DATABASE_URL` to its connection string in the shell or aaPanel's environment settings.
- The API requires `PORT` at startup. The dashboard build requires both `PORT` and `BASE_PATH`; use `BASE_PATH=/` when serving it at a domain root.
- Keep database and provider credentials out of source control. The app currently has no built-in login; protect the dashboard **and** `/api` with aaPanel access controls or an authenticated reverse proxy over HTTPS, and do not expose the API port publicly.

## Run locally

From this directory, install dependencies with `pnpm install --frozen-lockfile`. Create a PostgreSQL database, set `DATABASE_URL`, and apply the schema:

```sh
pnpm --filter @workspace/db run push
```

In one terminal, start the API:

```sh
PORT=8080 DATABASE_URL='postgresql://USER:PASSWORD@HOST:5432/DB' pnpm --filter @workspace/api-server run dev
```

In another terminal, start the dashboard:

```sh
PORT=5173 BASE_PATH=/ pnpm --filter @workspace/danewbreed-sender run dev
```

Open `http://localhost:5173`. Vite forwards `/api` requests to the API on port 8080.

## Build and deploy with aaPanel

Build from the workspace root (this directory):

```sh
pnpm install --frozen-lockfile
pnpm --filter @workspace/api-server run build
PORT=8080 BASE_PATH=/ pnpm --filter @workspace/danewbreed-sender run build
```

The API build is `artifacts/api-server/dist/index.mjs`; the static dashboard is `artifacts/danewbreed-sender/dist/public`. Host the dashboard files as the website document root and configure its web server to:

- Serve `/` from `artifacts/danewbreed-sender/dist/public`, with SPA fallback to `/index.html`.
- Proxy `/api/` to `http://127.0.0.1:8080`, preserving the `/api/` path and forwarding the `Host` and `X-Forwarded-For` headers.
- Enable HTTPS and access protection for both the website and API routes.

Run the API as an aaPanel-managed Node process from the workspace root with `NODE_ENV=production`, `PORT=8080`, and `DATABASE_URL` set in the process environment. Its start command is:

```sh
pnpm --filter @workspace/api-server run start
```

For a new database, back it up first, then apply the schema once from the workspace root with `DATABASE_URL` set:

```sh
pnpm --filter @workspace/db run push
```

Check `https://YOUR-DOMAIN/api/healthz` after deployment. This endpoint confirms the API process responds; it does not check database connectivity. Confirm the dashboard can load its data as a separate database check.

## Current build caveat

The workspace-wide `pnpm run build` currently stops at API TypeScript errors (including strict return-path diagnostics in route handlers). The API and dashboard package build commands above bypass that typecheck and produce deployable artifacts. The campaign analytics route's missing Drizzle `sql` import has been fixed.

## Important safety and operating notes

- There is no application login or role/access control. Keep the site private or enforce authentication at the reverse proxy; restricting only the HTML page while leaving `/api` public is not sufficient.
- Sender credentials and recipient data are stored in PostgreSQL. Restrict database access, use backups, and keep `DATABASE_URL` private.
- Use only properly opted-in recipients and follow applicable email/SMS consent, unsubscribe, and provider requirements.
- The API health route is `/api/healthz`; the campaign scheduler runs in the API process.

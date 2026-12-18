# Danewbreed Sender Pro

A self-hosted dashboard for managing email/SMS senders, contacts, and campaigns.

## Requirements

- Node.js 24 and pnpm
- PostgreSQL
- A `DATABASE_URL` connection string

## Run locally

Install dependencies from the repository root:

```sh
pnpm install --frozen-lockfile
```

Create a PostgreSQL database, set `DATABASE_URL`, and initialize its schema:

```sh
pnpm --filter @workspace/db run push
```

Start the API and dashboard in separate terminals:

```sh
PORT=8080 DATABASE_URL='postgresql://USER:PASSWORD@HOST:5432/DB' pnpm --filter @workspace/api-server run dev
```

```sh
PORT=5173 BASE_PATH=/ pnpm --filter @workspace/danewbreed-sender run dev
```

Open `http://localhost:5173`.

## Deploy with aaPanel

See the [setup and aaPanel deployment guide](./replit.md) for production build commands, static hosting, API proxying, and database setup.

**Security:** the app has no built-in login. Protect the dashboard and `/api` with HTTPS and reverse-proxy authentication, and do not expose the API port publicly.

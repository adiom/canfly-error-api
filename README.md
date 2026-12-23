# Canfly Error Tracking API

[![Status: Experimental](https://img.shields.io/badge/status-experimental-orange)](#status)
[![Tests: none](https://img.shields.io/badge/tests-none-lightgrey)](#limitations)
[![License: not specified](https://img.shields.io/badge/license-not%20specified-lightgrey)](#license)

A small Express/PostgreSQL API for recording visits to nonexistent pages (404s) on the Canfly website and retrieving the most recent recorded visits. It is an early-stage, single-service project: it was published in March 2025 with two commits, and the repository contains no tests, lockfile, or license file.

## History

The repository was created on 17 March 2025:

- `af2f0a9` — initial service: Express API, PostgreSQL table initialization, and Russian README.
- `7d2c483` — fixed handling of multiple `X-Forwarded-For` IP addresses by keeping the first address, widened the stored `ip` column to `VARCHAR(100)`, truncates unusually long IP strings, and logs original/processed IPs on insert failure.

The original Russian README described `/api/errors` as returning all visits and suggested placing `.env.local` in the project root. The current code actually limits the response to 1,000 rows and loads `.env.local` from the project's parent directory, as documented below.

## Status

Experimental. The service is a small, working Express application as far as the tracked source shows, but it has no automated checks, no documented production hardening, and no feature development since March 2025. Preserve its experimental scope; do not treat undocumented behavior as a guarantee.

## Requirements and setup

Based on the tracked source:

- Node.js (the exact supported version is not specified; `package.json` sets no `engines` field).
- An SSL-enabled PostgreSQL database. The connection pool always passes `ssl: { rejectUnauthorized: false }`, so a server that does not speak SSL will not connect.
- Dependencies from `package.json`: `express`, `pg`, `cors`, `dotenv`; `nodemon` is a dev dependency for `npm run dev`.

Installation and startup (not run as part of writing this documentation):

```bash
npm install
```

Set `DATABASE_URL` in the environment, or create `.env.local` in the **parent directory** of this repository. The app loads `../.env.local` relative to `index.js`, not `./.env.local`. Existing process environment variables take precedence over values in the file. Example format (use your own credentials; do not commit them):

```dotenv
DATABASE_URL=postgresql://USER:PASSWORD@HOST:PORT/DATABASE
```

If `DATABASE_URL` is missing at startup, the process logs an error and exits with code 1. `.env` and `.env.local` are ignored by git.

Start the service:

```bash
npm start        # node index.js
npm run dev      # nodemon index.js (development)
```

The server listens on `PORT`, defaulting to `3001`. Database initialization runs after the HTTP listener starts; it creates the `errors` table if missing and alters `errors.ip` to `VARCHAR(100)`. Initialization errors are logged but do not stop the server.

## API

The service is unauthenticated and enables CORS for all origins via `cors()` defaults.

### `POST /api/track-error`

Records one visit. Request body (JSON):

```json
{
  "path": "/missing-page",
  "userAgent": "Mozilla/5.0 ...",
  "referer": "https://example.com"
}
```

- `path` is required by the database schema (`NOT NULL`), but the route does not validate the body first; a missing `path` results in a `500` database error.
- `userAgent` and `referer` are optional and stored as provided.
- The client IP is taken from `X-Forwarded-For` if present, otherwise the socket remote address. Only the first comma-separated value is used. Values longer than 100 characters are truncated. The header is not verified, so clients or proxies can supply arbitrary values.
- Success response: `200` with `{"success": true}`.
- Failure response: `500` with `{"error": "Failed to save data"}`.

### `GET /api/errors`

Returns up to the 1,000 most recent rows from `errors`, ordered by `timestamp` descending. Each row contains the columns created by the initializer: `id`, `path`, `timestamp`, `ip`, `user_agent`, `referer`, `country`, `city`. The `country` and `city` columns exist in the schema but no tracked code populates them, so they are normally `null`. On failure the route returns `500` with `{"error": "Failed to fetch data"}`.

There is no pagination, filtering, authentication, rate limiting, or health-check endpoint.

## Data and schema

The only application table created is `errors`:

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `SERIAL PRIMARY KEY` | Generated identifier |
| `path` | `VARCHAR(255) NOT NULL` | Missing-page path |
| `timestamp` | `TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP` | Insert time |
| `ip` | `VARCHAR(100)` | First forwarded IP or socket address, truncated to 100 characters |
| `user_agent` | `TEXT` | Supplied `userAgent` |
| `referer` | `TEXT` | Supplied `referer` |
| `country` | `VARCHAR(100)` | Not populated by this repository |
| `city` | `VARCHAR(100)` | Not populated by this repository |

The service stores visitor IP addresses and user-agent/referer data. Treat the database and any logs containing IP addresses as sensitive; the route logs original and processed IPs when a database insert fails.

## Limitations

- No automated tests, test script, CI workflow, or dependency lockfile is tracked.
- No input validation on request bodies or length limits for `path` (other than the database column) and text fields.
- No authentication, authorization, rate limiting, or abuse protection; all endpoints accept traffic from any origin.
- Client IP trust relies directly on `X-Forwarded-For`, which is spoofable unless a trusted reverse proxy overwrites it.
- Database migrations are an inline `CREATE TABLE IF NOT EXISTS` plus a single `ALTER TABLE`; there is no migration tool.
- TLS certificate verification for PostgreSQL is disabled (`rejectUnauthorized: false`).
- Errors during database initialization are logged and swallowed, leaving the server running in a partially initialized state.
- No graceful shutdown/connection-pool cleanup is implemented.
- `country` and `city` are unused by the tracked code.
- No supported Node.js version is declared.

## Deployment

The README may be hosted on any platform that can run a Node.js process with outbound access to PostgreSQL and configure `PORT` and `DATABASE_URL`. No platform-specific configuration is tracked. Because `.env.local` is read from the parent directory, prefer environment variables in deployments. Do not commit credentials.

## License

No license file or `license` field is present in the repository. Licensing terms are not specified in the tracked source; do not assume a license.

## Project files

- `index.js` — entire API implementation and schema initialization.
- `package.json` — dependency list and `start`/`dev` scripts.
- `AGENTS.md` — working guidance for coding agents.
- `PLAN.md` — proposed future research and development, not implemented functionality.

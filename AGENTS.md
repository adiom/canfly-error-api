# AGENTS.md

## Scope and status

This repository is a small experimental Express/PostgreSQL service for recording Canfly 404 visits (`index.js`). It has two tracked commits from March 2025, no tests, no lockfile, and no license file. Treat the current behavior as experimental and preserve unrelated or experimental work in sibling projects.

## Core rules

- Do not invent features, endpoints, configuration, or deployment support that are not in the code.
- Do not change source code or licensing unless the task explicitly asks for it and the change is justified. In particular, do not add a license file or claim a license.
- Never commit secrets, real database URLs, `.env*` files, or IP-bearing production logs.
- Do not run installs, builds, or database migrations unless explicitly requested. Documentation-only tasks should not execute `npm install`, `npm start`, or schema changes.
- Keep documentation truthful: distinguish what exists in the tracked source from proposed work in `PLAN.md`.

## Architecture map

- `index.js` — the whole service:
  - loads `.env.local` from the **parent** directory (`../.env.local`);
  - requires `DATABASE_URL` or exits;
  - creates a `pg` pool with SSL and `rejectUnauthorized: false`;
  - creates/alters the `errors` table in `initializeDatabase()` after `listen`;
  - exposes `POST /api/track-error` and `GET /api/errors`;
  - enables unrestricted CORS and JSON parsing;
  - takes the first value of `X-Forwarded-For` or the socket address, truncating IPs to 100 characters;
  - returns at most 1,000 newest rows from `/api/errors`.
- `package.json` — dependencies (`express`, `pg`, `cors`, `dotenv`) and scripts (`start`, `dev`).
- `README.md` — user-facing documentation.
- `PLAN.md` — uncommitted proposals and research questions.

## Known constraints to preserve or account for

- No authentication, rate limiting, body validation, pagination, health check, or tests exist.
- `path` is `NOT NULL`; missing input surfaces as a database error (`500`).
- `country` and `city` columns exist but are not populated.
- Database initialization errors are logged and the server continues.
- PostgreSQL SSL is forced; local non-SSL databases may not connect.
- `npm run dev` requires `nodemon` from devDependencies; there is no `test` or `lint` script.
- The original README was Russian and inaccurate about `.env.local` location and result limiting; the current README documents the code as tracked.

## Change guidance

- If asked to add functionality, prefer smallest changes in `index.js` style, add validation/migrations deliberately, and update `README.md` and `PLAN.md` statuses accordingly.
- Any future schema change should be safe for existing deployments; the current `ALTER TABLE` is inline and unversioned.
- Be cautious with visitor IP/user-agent data: avoid logging or exposing more personal data than necessary.
- Do not perform destructive git operations or overwrite unrelated sibling directories/projects.

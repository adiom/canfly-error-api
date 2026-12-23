# PLAN.md

This file lists possible future research and development for the experimental Canfly error-tracking API. Nothing here is implemented or promised; the current service remains as described in `README.md`.

## Near-term reliability

- **Tests:** Add unit/integration tests for `/api/track-error` and `/api/errors`, including missing `path`, multi-value/long `X-Forwarded-For`, database failures, and the 1,000-row limit. Add an `npm test` script and CI only if desired.
- **Startup behavior:** Decide whether database initialization failure should prevent listening. Report readiness clearly and consider graceful shutdown (`pool.end()`).
- **Migrations:** Replace ad hoc `CREATE TABLE`/`ALTER TABLE` startup queries with versioned migrations, while preserving existing `errors` rows and the widened `ip` column.
- **Configuration:** Make PostgreSQL SSL configurable instead of always forcing `ssl: { rejectUnauthorized: false }`, and document supported Node.js versions (`engines`).
- **Lockfile:** Decide whether to track `package-lock.json` for reproducible installs.

## API hardening and correctness

- **Validation:** Validate required `path`, field types, and length limits before querying PostgreSQL; return consistent `400` errors instead of `500` on malformed input.
- **Trusted proxy IP handling:** Avoid trusting arbitrary `X-Forwarded-For` values; document or configure proxy trust, and decide how to handle IPv6 and long forwarded chains.
- **Abuse controls:** Research authentication for write/read endpoints, rate limiting, request size limits, and tighter CORS policy for the Canfly frontend.
- **Read endpoint:** Consider pagination/filtering (path, date range, status) instead of a fixed latest-1,000 response; define a stable response contract.
- **Unused columns:** Decide whether to populate `country`/`city` from a trusted geolocation source, remove them later via migration, or document their reserved status.
- **Health endpoint:** Consider a liveness/readiness endpoint that does not expose sensitive data.

## Privacy and retention

- Define retention/deletion policy for stored IP addresses, user agents, and referers.
- Minimize error logs that include original and processed IP addresses.
- Document who may access `/api/errors` and how data is protected at rest and in transit.

## Product questions

- Clarify how the Canfly frontend is meant to call `/api/track-error` (SPA route changes, server-side 404 handling) and whether duplicate visits should be deduplicated.
- Decide whether the API is still needed, whether `country`/`city` enrichment belongs here or in another service, and whether the project should remain experimental or be archived.
- Preserve sibling/experimental projects; any future work should stay scoped to this repository unless explicitly coordinated.

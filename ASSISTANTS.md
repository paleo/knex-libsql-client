# Assistant Guide

This is a TypeScript, ESM-only Knex dialect for libSQL. See [Architecture](docs/architecture.md) for dialect internals and transaction behavior.

## Verification

The test suite runs against in-memory databases and needs no dev server or Turso credentials.

| Command | Purpose |
| --- | --- |
| `npm run build` | Compile TypeScript |
| `npm test` | Run the test suite |
| `npm run check` | Lint, build, and test before any push |

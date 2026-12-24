# Dependency upgrade and minimatch override

-- Grok 4.7, 2026-12-24

## What was done

Direct dependencies were moved to current npm releases with pnpm: `mysql2` 3.26.6 → 3.27.0. `dotenv` 18.0.10 and `nodemon` 3.1.14 were already latest.

`nodemon` still declares `minimatch: ^10.2.1`, so a normal upgrade left `minimatch@10.2.6` in the lockfile. That version is covered by the open `minimatch` advisories patched in `>= 11.0.8`. A pnpm override now resolves `minimatch` to `11.0.22`, the current 11.x release. `pnpm audit` reports no known vulnerabilities.

The lockfile was regenerated so compatible transitives moved to the newest versions allowed by their parents, including `@types/node` 26.1.2 → 26.6.12, `undici-types` 8.3.0 → 8.9.0, and `brace-expansion` 5.1.4 → 5.1.6. Major bumps such as `chokidar` 6 or `picomatch` 4 would leave `nodemon`'s declared ranges.

## Verification

- `pnpm test`: 21/21 pass against a local MySQL 8.0 server.
- `DB_NAME=test pnpm parse pseudo.sql` reconstructs the sample dump after seeding `schema.sql` and `test.sql`.
- `pnpm why minimatch` shows a single resolved version, `11.0.22`, under `nodemon`.

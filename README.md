# Northline Yard: API test suite (Playwright + TypeScript)

Requirement-driven tests for the parts-issue service (build `yrd-7`). Playwright Test is used as an HTTP client (no browser). SQLite is read through Node's built-in `node:sqlite` (read-only), so there is nothing native to compile.

Files for the reviewer: `DEFECTS.md` (12 defects with evidence), `STRATEGY.md` (what was automated, what was not, the open question).

## Prerequisites

- **Node 22** (22.13 or newer; Node 24 can hang the included Playwright suite, so stay on 22).
- The original assessment pack, unzipped. The yard binaries and `yard.sqlite` are not part of this submission.

## Setup

Put this folder **inside the unzipped pack**, next to `yard.sqlite` (the tests find the database at `../yard.sqlite`). Or put it anywhere and set `YARD_DB=/full/path/to/yard.sqlite`.

```
<pack>/
  yard.sqlite
  start.sh / start.ps1
  northline-yard-*
  northline-parth-birla-submission/   <- this folder
```

```bash
# 1. back up the pristine database once (outside the pack)
cp yard.sqlite ~/yard.sqlite.pristine

# 2. terminal A: start the service and leave it running (http://127.0.0.1:4177)
chmod +x start.sh northline-yard-*
./start.sh                      # Windows: .\start.ps1

# 3. terminal B: install and run
cd northline-parth-birla-submission
npm install
npm test
```

`npm test` is the one command that runs everything.

## What the result means

The build under test has known defects. Tests that assert the requirement and currently fail are tagged `[D-n]` in their title and marked as **expected failures** with `test.fail()`, so:

- `npm test` is green on this build. The 20 `[D-n]` tests (covering 12 defects) show as expected failures; the one `BLOCKED OQ-1` test is skipped (see `STRATEGY.md`).
- If a defect is fixed, its test turns red with "expected to fail but passed". Delete the `knownDefect(...)` line in that test.
- `npm run test:strict` ignores the markers and shows the raw failures (20 on this build), each one traceable to an entry in `DEFECTS.md`.

Nothing is rewritten so that a bug becomes the expected result: every assertion states what `REQUIREMENTS.md` says.

## Configuration (all optional)

| Variable | Default |
| --- | --- |
| `YARD_BASE_URL` | `http://127.0.0.1:4177` |
| `YARD_DB` | `../yard.sqlite` |
| `YARD_BUILD_ID` | `yrd-7` |
| `YARD_CLERK_TOKEN`, `YARD_SUPERVISOR_TOKEN`, `YARD_AUDITOR_TOKEN`, `YARD_CLERK_DAL_TOKEN` | tokens from `DATA_DICTIONARY.md` |
| `YARD_PACK_DIR` | first discovered sibling pack directory |

`npm test` starts `northline-yard-*` automatically when the service is not already running. The extracted pack directory may be supplied explicitly with `YARD_PACK_DIR=/full/path/to/pack`.

## Resetting the database

API calls change `yard.sqlite`. Tests create their own rows (unique idempotency keys) and compare before/after values, so they can be re-run, but a few depend on seed data (`seed-boundary` issue, Dallas bearing stock) and stock is consumed on every run. For a clean, repeatable run:

1. Stop the service (Ctrl+C).
2. Delete `yard.sqlite-wal` and `yard.sqlite-shm` if they exist. SQLite keeps pending writes in these; restoring only the `.sqlite` file silently replays the old rows on top of your copy.
3. Copy your pristine backup over `yard.sqlite`.
4. Start the service again.

## Layout

```
tests/
  support/config.ts   tokens, warehouses, SKUs, DB path
  support/api.ts      request helpers, knownDefect() marker
  support/db.ts       read-only SQL helpers (ledger sum, rows by key, ...)
  auth.spec.ts        401s, X-Yard-Build on every response class
  create.spec.ts      create rules, validation, roles, decoy SKU in two warehouses
  idempotency.spec.ts Idempotency-Key rules
  void.spec.ts        void rules, ledger, roles, blocked scenario
  balance.spec.ts     balance contract, scoping
  money.spec.ts       exact integer cents
  list-and-read.spec.ts  paging, filters, scoping, Chicago date, cross-warehouse reads
```

Tests that query SQLite: `create` (issue row + ledger), `idempotency`, `void` (ledger movements, unchanged rows), `balance`, `money`, `list-and-read` (page contents, totals, boundary row).
# northline-assesment

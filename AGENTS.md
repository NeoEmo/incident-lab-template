# AGENTS.md

## What this repo is

- Hexlet incident-lab template: a small Node 26 shop app that intentionally contains defects. Failures from `make traffic` are expected in the baseline, not a broken setup.
- Expected workflow (see the Russian `README.md`): investigate `var/` logs, create an issue, add a regression test, fix the app on a branch, verify with the fixed SHA, and open a PR against `main`. Existing tests cover only basic behavior, not every defect.
- The repository contains the app only, not the incident agent. Do not add model API keys or GitHub tokens to Compose or Actions; GitHub access belongs to the separate publishing component.

## Commands

- Host development uses `mise` (pinned Node 26, pnpm 12, hk, and lint tools): `mise run setup` installs dependencies and git hooks; `mise run fix` formats.
- Full local/CI gate: `mise run check` runs `hk check --all` (oxfmt, oxlint, stylelint, hadolint, rumdl, typos, jactionlint, typecheck, knip, lychee) and then `pnpm test`.
- `pnpm lint` is narrower: `pnpm typecheck && oxlint . && oxfmt --check .`. It does not run stylelint, knip, or other hk checks.
- Tests: `pnpm test` (Vitest, `tests/**/*.test.ts`). Single file: `pnpm exec vitest run tests/application.test.ts`; filter by name with `-t "<pattern>"`.
- No build step or transpiler: Node 26 executes `.ts` directly via type stripping. Keep syntax erasable (`erasableSyntaxOnly`) and use `.ts` extensions in imports.

## Docker lab and telemetry

- `make up` requires Docker Compose and `make`; host Node/pnpm are not needed. The app listens on `127.0.0.1:8080`; use `APP_PORT=8088 make up` on a port conflict.
- `make traffic` sends real requests (default `ROUNDS=3`), `make events` prints parsed Sentry events, `make down` stops while keeping data, and `make reset` deletes only this lab's `var/` data (run `make up` again afterwards).
- `var/` is bind-mounted from the working tree and gitignored: `shop.sqlite`, `requests.jsonl`, `events.jsonl`, `envelopes.jsonl`. Requests log `requestId`/`runId`/`release`/`status`; Sentry events carry `tags.request_id`/`tags.run_id`. `/health` is not logged.
- For a verifiable run, set `RELEASE` to the git SHA (default `local` is not suitable for verification) and use explicit `RUN_ID`/`TRAFFIC_RUN_ID`. Commit before `make up`: `git rev-parse HEAD` must describe the image contents. Traffic propagates `x-run-id`; absence of new errors alone is not proof—require successful control traffic for that release and run.
- The Sentry SDK uses a local file transport with a dummy DSN; no cloud Sentry account/network transport is needed.

## Architecture

- `src/server.ts` is the entrypoint: raw `node:http` server with manual routing and a fixed static asset allowlist from `public/` (no framework). Each request runs in `Sentry.withIsolationScope`; unhandled route errors are captured and returned as 500 with `eventId`/`requestId`.
- `public/api.js` exports `searchUrl`, shared by the browser client (`public/app.js`) and `scripts/traffic.ts`; keep the query contract aligned across client, traffic, and server.
- `src/telemetry.ts` initializes Sentry and appends envelopes/events/requests to `DATA_DIR`. `src/store.ts` opens `node:sqlite` `DatabaseSync`, creates schema/seed data on module load, stores prices in kopecks, and only returns active products. Business logic lives in `src/cart.ts`, `src/checkout.ts`, and `src/search.ts`.
- `src/config.ts` defines env defaults: `DATA_DIR=var`, `RELEASE=local`, `RUN_ID=manual`. `scripts/events.ts` supports `FILTER_RUN_ID` and `FILTER_RELEASE`.
- `tests/application.test.ts` spawns the real server with a temp `DATA_DIR`, `PORT=0`, and `ENABLE_TEST_ERROR=1`; `/__test__/error` is a telemetry probe. No external DB service is required.

## Commit and CI conventions

- Commits and PR titles must use Conventional Commits (enforced by commitlint/hooks and the `pr-title` workflow; PR titles become squash-commit messages).
- `check.yml` runs setup, full checks, commit-range commitlint, `betterleaks`, `osv-scanner --lockfile pnpm-lock.yaml`, then a container smoke test (`make up`, `make traffic`, `docker compose run --rm --no-deps app pnpm test`).
- Automatic merge and deploy are disabled. PRs target `main`; link the PR/report to the exact verified SHA.

---
paths:
  - "**/opencollection.yml"
  - "**/bruno/**/*.yml"
  - "**/bruno/**/*.md"
  - "**/bruno/**/.env.sample"
---
# Bruno conventions (every API collection)

Keep API collections as tests that say pass or fail on their own, with no secret in a committed file. This file is a digest of the notes in the `bruno-conventions` folder of the programming-conventions repository, which hold the reasons and sources. Read the matching note before a large change or when a rule here is unclear. The digest was synced with the notes on 2026-12-03; update it by hand whenever a note changes.

## How to apply

- New and edited collections follow this file. Existing collections keep their layout unless asked; a committed secret is the exception and is fixed when found.
- The API provider's specification comes first (paths, headers, signature rules, response codes), then the project's own collection conventions, then this file, then Bruno's docs.
- Targets Bruno 4.x and OpenCollection YAML (Bruno 3.0+).

## Layout and naming

- One collection per API or service and per direction, in a `bruno/` folder: `opencollection.yml`, `folder.yml` per folder, one `.yml` per request, `environments/<context>.yml`, `bundled: false`.
- One request per endpoint and method, sent as the positive case. Every other case is a saved example on that request, not a request of its own. Folders only where the API has groups.
- Requests: `<service code> - <Name>` (`73 - Access Token`), or the endpoint's plain name. Examples: `<HTTP> <responseCode> - <case>` (`401 4017300 - invalid-signature`), case in kebab-case.
- `auth: type: none` on a request whose script sets `Authorization`; `encodeUrl: false` when a signature covers the literal path.

## Environments and secrets

- Environment files are committed: base URLs, paths, non-secret IDs and `CASE_*` variables only, each with a `description`. Placeholders read `REPLACE_WITH_<WHAT>`.
- Secrets, by preference: a secret manager; `secret: true` variables (Bruno keeps the value encrypted locally); or the collection's git-ignored `.env`, read with `bru.getProcessEnv` or `{{process.env.NAME}}`.
- Commit `.env.sample` with every name and a fake value; add `!.env.sample` where `.env*` is ignored. Prefix names by purpose (`CALLBACK_CLIENT_SECRET`) so exported shell variables cannot override them. Keep a private key as a file path.
- Never commit a secret, a script-produced token or signature, or real customer data. A pushed secret is compromised: rotate it first, then remove it and clean the history.

## Scripts and tests

- `runtime.scripts`: `before-request` builds and signs, `tests` checks. Each request's script works when sent alone; CommonJS `require` only.
- The first comment states the signing formula and the request that must run first. Sign the exact bytes sent: `JSON.stringify` the body, hash it, `req.setBody(minified)`. Mark script-owned headers `set by script`.
- Safe Mode when `crypto-js` is enough; Developer Mode for `fs` or Node `crypto` (RSA), stated in the guide and as `--sandbox developer`.
- When a script sets signed headers, a `CASE_<service>` variable (default `positive`) picks the case from a table of case to expected result; an unknown case stops with the valid list.
- Every request has a `tests` script: HTTP status, plus `responseCode` and `responseMessage` for SNAP, plus one or two proving fields on success. Test names read `<case>: <expectation>`.
- Pass values between requests with `bru.setVar`/`bru.getVar` (JSON strings for objects). Never `bru.setEnvVar` for tokens, signatures or bodies: Bruno 4 writes it to the environment file.
- Generate unique IDs in the script so a request can be resent unchanged.

## Documentation

- `00 - <Name> Guide.md` at the collection root, in the repository's notes format: summary, a case table matching the scripts, setup, order, checks outside Bruno, and whether it has been run end to end and against which version.
- Examples show each case's change with placeholders for computed values. Recorded responses keep only meaningful headers and no tokens, signatures or customer data. The guide says whether examples were recorded (date, version) or written from the spec.

## Running

- Data-changing collections run against local or test systems; environment names say which, and production is never the default.
- CLI: `@usebruno/cli` pinned to the app's version, run from the collection root, `bru run --env <ctx> --sandbox developer --reporter-junit results.xml`, cases via `--env-var CASE_25=<case>`. Secrets from masked CI variables or `--secrets-env-file`; keep the JUnit report, not raw responses.

## Notes index

Each file is in the `bruno-conventions` folder of the programming-conventions repository.

- `01-principles-and-sources.md`: principles, precedence, applying the notes, decisions to review
- `02-collection-layout.md`: format, one collection per API, requests and examples, naming
- `03-environments-and-secrets.md`: environment files, secrets, `.env` and `.env.sample`, committed secrets
- `04-scripts-signing-and-tests.md`: signing, Safe and Developer Mode, case variables, tests, runtime variables
- `05-documentation.md`: the guide, examples, request docs
- `06-running-and-ci.md`: where collections run, the app, the CLI in CI

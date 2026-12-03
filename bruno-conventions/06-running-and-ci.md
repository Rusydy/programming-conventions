# Running Bruno Collections

## Summary

A collection runs in the Bruno app, request by request or with the Collection Runner, and in CI with the Bruno CLI. Either way it runs against a local or test environment, never production by accident, and with secrets that come from outside the committed files.

## Rules

### Where a collection runs

- Collections that create or change data (a payment, a virtual account) run against a local or test system. Name the environment after the context, so `production` is never the default choice.
- A production environment, when one exists, holds no `CASE_*` negative cases that change data, and its guide says which requests are safe to send.
- Every positive call that stores data writes to the target's database; use a throwaway database for repeated local runs.

### In the app

- Send the request that others depend on first (a token), then the rest in the guide's order.
- For each case, set the `CASE_*` variable and send; the Tests tab shows whether the response matched. Set the variable back to `positive` afterwards.
- The Collection Runner runs every request once with the current `CASE_*` values.

### With the CLI

- The CLI is the npm package `@usebruno/cli`. Pin its version to the app's (`@usebruno/cli@4.4.0`) in a `package.json` or the CI image, not with an unpinned `npx`.
- Run from the collection root:

```bash
bru run --env local --sandbox developer --reporter-junit results.xml
```

- Override a variable with `--env-var KEY=VALUE` (repeatable), for example to run a negative case: `--env-var CASE_25=invalid-signature`.
- Pass secrets through the CI system's masked variables, which reach scripts through `process.env`, or through `--secrets-env-file` for a secret manager. Never write them into a file that is committed or kept as an artefact.
- Keep the JUnit report as the CI artefact; do not keep raw responses, which may hold tokens.

## Sources and raw notes

Pages read on 2026-12-03:

- [Bruno CLI installation](https://docs.usebruno.com/bru-cli/installation): the `@usebruno/cli` package.
- [Run command](https://docs.usebruno.com/bru-cli/run/overview) and [run options](https://docs.usebruno.com/bru-cli/run/options): `bru run` from the collection root, `--env`, `--env-var` (repeatable), `--sandbox safe|developer` (safe is the default), `--reporter-junit`, `--reporter-json` and `--reporter-html`, and `--secrets-env-file` for secret managers.
- The safety rules on environments and data follow the SDLC and infrastructure sets; the CLI rules on pinning follow [infra-conventions](../infra-conventions/01-principles-and-sources.md) (pin every tool and image).

# Bruno Principles and Sources of Truth

## Summary

These notes cover API collections kept in [Bruno](https://www.usebruno.com/), the offline API client that stores every request as a plain file in Git. They fix one shape for a collection, so that anyone can open it, pick a case, send it and see at once whether the API answered as it should. They also keep secrets out of the files that get committed.

Bruno's own documentation covers secrets, environments, scripts and the CLI, but it gives no guidance on how to lay out a collection, name requests or structure tests. The notes on those topics are this author's convention, taken from collections that test SNAP (Bank Indonesia's open API standard) bank APIs and a payment callback receiver. Each note says which rules come from the docs and which are house style.

The set targets Bruno 4.x with collections saved in OpenCollection YAML (Bruno 3.0 and later).

## Rules

### Principles

1. **A collection is a test, not a scrapbook.** Every request checks its own response, so a run says pass or fail without anyone reading JSON by eye ([scripts and tests](04-scripts-signing-and-tests.md#tests)).
2. **One request per endpoint; cases are examples.** A reader sees the API's surface in the request list, and the cases under each request ([layout](02-collection-layout.md#requests-and-examples)).
3. **Nothing secret in a committed file.** Environment files hold names and non-secret values. Secrets come from a git-ignored `.env`, Bruno's secret variables or a secret manager ([secrets](03-environments-and-secrets.md#secrets)).
4. **Scripts do the signing; people choose the case.** A script builds what the API's signature rules need, and a variable chooses the case, so a hand edit is never silently overwritten ([scripts](04-scripts-signing-and-tests.md#choosing-a-case)).
5. **Write down what was recorded and what was assumed.** A saved example says whether its response was recorded from a real call or written from the specification ([documentation](05-documentation.md)).
6. **Never test against production by accident.** Collections that create data run against a local or test environment, and the environment name says which ([running](06-running-and-ci.md#where-a-collection-runs)).

### Order of precedence

When two sources disagree, the lower number wins.

1. The API provider's specification (for example a bank's SNAP guide): paths, headers, signature rules and response codes.
2. The project's own written conventions for its collection.
3. The notes in this folder.
4. The [Bruno documentation](https://docs.usebruno.com/).
5. Community posts about Bruno.

### Applying the notes

- **New collections** follow every note from the first request.
- **Existing collections:** apply the notes to the requests you add or change. Convert the rest only when someone asks. The exception is a secret found in a committed file: remove it and rotate it when found ([secrets](03-environments-and-secrets.md#a-secret-that-was-committed)).
- **Collections owned by others** follow their own conventions first.
- **Agent rule:** a condensed digest of these notes is in [agent-rules/rules/bruno.md](../agent-rules/rules/bruno.md). Install it as a user-level Claude Code rule, as [agent-rules](../agent-rules/README.md) describes. Its `paths` field loads it for `opencollection.yml` and for YAML and Markdown files under a `bruno/` folder. The digest is a manual copy: update it in the same change whenever a note here changes, and bump the sync date in its first paragraph.

### How the notes fit together

```plaintext
collection (opencollection.yml)
 ├── environments/<context>.yml ── non-secret values, CASE_* variables
 ├── .env (ignored) / .env.sample ── secrets for scripts
 ├── <code> - <Name>.yml ── one request per endpoint
 │     ├── before-request script ── signs, applies the chosen case
 │     ├── tests script ── checks status and response code for that case
 │     └── examples ── one saved example per case
 └── 00 - <Name> Guide.md ── cases, expected results, order, setup
```

### Decisions to review

These are the choices made where Bruno's documentation is silent. Each one says where to change it.

| # | Decision | Reason | Change it in |
| - | -------- | ------ | ------------ |
| 1 | Collections are saved as OpenCollection YAML, not `.bru` | Plain YAML that other tools can read; Bruno 3.0 and later support it | [layout](02-collection-layout.md#format) |
| 2 | One request per endpoint, each case a saved example on it | The request list stays the size of the API, and Bruno can send an example with Try | [layout](02-collection-layout.md#requests-and-examples) |
| 3 | Requests are named `<service code> - <Name>` and examples `<HTTP> <responseCode> - <case>` | The service code matches the provider's test lists, and an example's name states its expected result | [layout](02-collection-layout.md#naming) |
| 4 | A `CASE_<service>` environment variable chooses the case when a script signs the request | A script overwrites signed headers on every send, so a hand edit to them would be lost | [scripts](04-scripts-signing-and-tests.md#choosing-a-case) |
| 5 | The committed template for `.env` is `.env.sample`, Bruno's own name; a repository that ignores `.env*` adds `!.env.sample` | One name everywhere, and the one Bruno's documentation uses | [secrets](03-environments-and-secrets.md#the-env-file) |
| 6 | Scripts pass values between requests with `bru.setVar`, never `bru.setEnvVar` | In Bruno 4, `setEnvVar` writes the value into the environment file on disk | [scripts](04-scripts-signing-and-tests.md#passing-values-between-requests) |
| 7 | Every request has a `tests` script; SNAP requests check `responseCode` and `responseMessage` too | A run must say pass or fail on its own | [scripts](04-scripts-signing-and-tests.md#tests) |
| 8 | Each collection has a `00 - <Name> Guide.md` in the notes format of the repository that holds it | The cases, the order and the setup are written once, next to the requests | [documentation](05-documentation.md) |
| 9 | The rules apply to new and edited collections; existing ones are converted only on request | Same policy as the other sets, so each review stays small | [Applying the notes](#applying-the-notes) |

## Sources and raw notes

Pages read on 2026-12-03:

- [Secrets management overview](https://docs.usebruno.com/secrets-management/overview), [DotEnv file](https://docs.usebruno.com/secrets-management/dotenv-file) and [Secret variables](https://docs.usebruno.com/secrets-management/secret-variables): the three ways to keep secrets, `.env` at the collection root, the `.env.sample` template, `secret: true` in YAML environments with values kept in Bruno's encrypted local store.
- [process.env variables](https://docs.usebruno.com/variables/process-env) and [runtime variables](https://docs.usebruno.com/variables/runtime-variables).
- [JavaScript API reference](https://docs.usebruno.com/testing/script/javascript-reference), [inbuilt libraries](https://docs.usebruno.com/testing/script/inbuilt-libraries) and [JavaScript sandbox](https://docs.usebruno.com/get-started/configure/javascript-sandbox).
- [OpenCollection YAML overview](https://docs.usebruno.com/opencollection-yaml/overview) and [response examples](https://docs.usebruno.com/send-requests/res-data-cookies/response-examples).
- [Bruno CLI](https://docs.usebruno.com/bru-cli/overview), [run command](https://docs.usebruno.com/bru-cli/run/overview) and [run options](https://docs.usebruno.com/bru-cli/run/options).
- The docs index (`llms.txt`) has no page on collection layout or naming; the house-style rules have no upstream source.

The house style was built and checked on two collections in the author's notes repository on 2026-12-03: `SNAP-DevSite` (outbound SNAP calls to the ASPI sandbox) and `BNI-VA-Callback-Service` (inbound BNI VA callbacks to the KlikCair receiver), with Bruno 4.4.0.

# Bruno Environments and Secrets

## Summary

An environment file is committed, so it holds only what is safe to publish: base URLs, paths, IDs that are not secret, and the `CASE_*` variables. Secrets reach a request through a git-ignored `.env` at the collection root, through Bruno's secret variables, or through a secret manager. A secret that was committed is treated as leaked.

## Rules

### Environments

- One environment file per context: `local`, `staging`, `production`, plus a named test context when a provider has one (`aspi-sandbox`). The file name is the context name.
- Give every variable a `description` that says where its value comes from and what it must equal, such as "Must equal BNI_CALLBACK_CLIENT_ID in the receiver's .env".
- Use `UPPER_SNAKE_CASE` names. Values a script computes on every send (timestamps, signatures, tokens) are not environment variables; they are runtime variables ([scripts](04-scripts-signing-and-tests.md#passing-values-between-requests)).
- Put a placeholder that cannot be mistaken for a real value in fields the user must fill: `REPLACE_WITH_<WHAT>`.

### Secrets

Use one of these three, in this order of preference:

1. **A secret manager** (Bruno 4: HashiCorp Vault, AWS, Azure Key Vault, Google Cloud Secret Manager) for credentials a team shares. The environment holds the reference, never the value.
2. **Secret variables** for a value a person types once: mark it `secret: true` in the environment file. Bruno writes only the name to the file and keeps the value in its encrypted local store.
3. **The collection's `.env` file** for values a script needs in raw form, such as a signing key or an HMAC secret. Scripts read them with `bru.getProcessEnv("NAME")`; requests and environments with `{{process.env.NAME}}`.

A secret is any credential, private key, client secret, password, access or refresh token, or signature that can be replayed. A client ID or partner ID is not secret unless the provider says so.

### The `.env` file

- It lives at the collection root, next to `opencollection.yml`, and is ignored by Git.
- Commit `.env.sample` beside it with every name and a fake value, plus a comment that says where each real value comes from. If the repository ignores `.env*`, add `!.env.sample` to its `.gitignore`.
- Prefix names with the collection's purpose (`CALLBACK_CLIENT_SECRET`) rather than reusing a service's own variable names (`BNI_CLIENT_SECRET`): a shell that exports the service's variables would otherwise override the file.
- Store a private key as a path (`CALLBACK_PRIVATE_KEY_FILE`) read with `fs`, not as a one-line PEM with escaped newlines.

### What never goes in a committed file

- A secret, under any name.
- A token or signature that a script produced. Bruno 4's `bru.setEnvVar` writes to the environment file on disk, so a script that stores a token with it puts the token in the next commit.
- Real customer data in a request body or a saved example.

### A secret that was committed

A pushed secret is compromised. Rotate it with the provider first, then remove it from the file, then clean the history if the repository is shared. Treat this as an exposure: fix it when found, even in an existing collection that otherwise keeps its old layout.

## Sources and raw notes

Pages read on 2026-12-03:

- [Secrets management overview](https://docs.usebruno.com/secrets-management/overview): secret variables, the DotEnv file and secret managers.
- [DotEnv file](https://docs.usebruno.com/secrets-management/dotenv-file): `.env` at the collection root, `{{process.env.NAME}}`, bracket notation for dotted names, and a `.env.sample` without real values for sharing the structure. Bruno 3.1.0 adds workspace-level variables managed in the app.
- [Secret variables](https://docs.usebruno.com/secrets-management/secret-variables): `secret: true` in YAML environments; only the name is written to the file, and the value is kept encrypted locally.
- [JavaScript API reference](https://docs.usebruno.com/testing/script/javascript-reference): `bru.getProcessEnv(key)`, and `bru.setEnvVar` persisting to disk by default in Bruno 4, with the former `persist` option removed.
- [Bruno CLI run options](https://docs.usebruno.com/bru-cli/run/options): `--secrets-env-file` for secret managers, and secret variables passed with `--env-var` because the CLI does not store them.
- The rule on committed secrets follows [infra-conventions](../infra-conventions/01-principles-and-sources.md): a pushed secret is compromised.

# Bruno Collection Layout

## Summary

A collection is one folder per API or service, saved as OpenCollection YAML. It holds one request per endpoint, with each test case saved as an example on that request, one environment file per context, and a guide. The request list then reads like the API's table of contents, and the cases sit under the endpoint they test.

## Rules

### Format

- Save collections as OpenCollection YAML (`.yml`), available from Bruno 3.0. A collection in the older `.bru` format keeps it until someone converts the whole collection in one change.
- The files are `opencollection.yml` at the root, `folder.yml` in each folder, one `.yml` file per request, and `environments/<context>.yml`.
- Keep `bundled: false` so that every request stays its own file and its own diff.

### One collection per API

- One collection per API or service under test, in a `bruno/` folder of the repository that documents or owns it. Name the folder after the API in PascalCase-with-hyphens, as the provider names it: `SNAP-DevSite`, `BNI-VA-Callback-Service`.
- Do not mix two providers or two directions in one collection. Calls KlikCair makes to a bank and callbacks a bank makes to KlikCair are two collections, because their base URLs, credentials and signing differ.

### Requests and examples

- **One request per endpoint and method.** The request is the positive case, ready to send.
- **Each other case is a saved example on that request,** not a request of its own. An example stores the request it sends (headers and body) and the response it expects. Bruno can send an example with **Try**, which uses the active environment and leaves the saved example unchanged.
- When a script signs the request, choose the case with a variable instead ([choosing a case](04-scripts-signing-and-tests.md#choosing-a-case)). The examples then document each case's change and expected response.
- Use folders only where the API has groups (`Auth`, `Money-In`, `Money-Out`). A collection with four requests has no folders.

### Naming

- **Requests:** `<service code> - <Name>` when the provider numbers its services, as SNAP does (`73 - Access Token`, `25 - VA Payment`), otherwise the endpoint's plain name (`Health`, `Version`). The file name is the request name plus `.yml`.
- **Examples:** `<HTTP status> <responseCode> - <case>`, such as `401 4017300 - invalid-signature`. Without a response code: `<HTTP status> - <case>`. The case name is lower-case kebab-case and matches the `CASE_*` value that sends it.
- **Folders:** the provider's group name, with `seq` in `folder.yml` setting the order.
- **Guide:** `00 - <Name> Guide.md` at the collection root, so it sorts first ([documentation](05-documentation.md)).

### Example tree

```plaintext
bruno/BNI-VA-Callback-Service/
├── opencollection.yml
├── .env.sample            # committed: names and fake values
├── .env                   # ignored: real secrets
├── environments/
│   └── local.yml
├── 00 - Testing Guide.md
├── Health.yml
├── Version.yml
├── 73 - Access Token.yml  # 9 examples
└── 25 - VA Payment.yml    # 14 examples
```

### Request settings

- Set `auth: type: none` on a request that builds its own `Authorization` header in a script, so collection-level auth never adds a second one.
- Keep `encodeUrl: false` when a signature covers the literal path, so Bruno does not re-encode it after signing.

## Sources and raw notes

- [OpenCollection YAML overview](https://docs.usebruno.com/opencollection-yaml/overview): YAML requests from Bruno 3.0.0, the `opencollection.yml`, `folder.yml` and `environments/*.yml` files.
- [Response examples](https://docs.usebruno.com/send-requests/res-data-cookies/response-examples): examples are read-only snapshots of a request and response; Try sends a transient copy with the active environment.
- The one-request-per-endpoint layout and the naming are house style, read on 2026-12-03 from the `SNAP-DevSite/Auth/Signature Service.yml` request, which keeps its cases as examples.

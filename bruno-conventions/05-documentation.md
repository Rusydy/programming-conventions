# Bruno Collection Documentation

## Summary

Each collection has a guide next to its requests. It lists every case with the response it should get, the order to send requests in, and the setup a new reader needs. Saved examples say whether their responses were recorded or written from the specification.

## Rules

### The guide

- Name it `00 - <Name> Guide.md` and put it at the collection root. Write it in the notes format of the repository that holds the collection; a repository without one uses the sections below.
- **Summary:** what the collection tests, which direction the calls go, and which other collection covers the rest.
- **Cases:** a table of request, `CASE_*` value and expected result (HTTP status, response code, message). It must match the scripts' case tables.
- **Setup:** what to start, how to fill `.env` from `.env.sample`, which environment to pick and which of its values must match the system under test, and whether Developer Mode is needed.
- **Order:** which request must run first and why (a token, a body that a later case resends).
- **Checks outside Bruno:** commands that confirm side effects, such as a database query after a payment.
- **Status:** whether the collection has been run end to end, and against which version of the system.

### Examples

- Each example's request shows what the case changes, with a placeholder where a script computes the value: `<valid signature with one character changed>`.
- A recorded response keeps only the headers that matter (`content-type`). Replace tokens, signatures and customer data with placeholders before saving.
- Say in the guide whether the example responses were recorded from a real call (with the date and the version called) or written from the specification or the code. Re-record them when the system changes its responses.

### Docs on a request

- Use the request's `docs` field for one paragraph: what the request does, which variable picks the case, and what it depends on. Longer material goes in the guide.

## Sources and raw notes

- [Response examples](https://docs.usebruno.com/send-requests/res-data-cookies/response-examples): an example stores the request and the response data and headers, and can be created from a response or by hand.
- The guide's content is house style, first used in `BNI-VA-Callback-Service/00 - Testing Guide.md` on 2026-12-03.

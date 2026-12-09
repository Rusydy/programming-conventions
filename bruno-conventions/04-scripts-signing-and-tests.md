# Bruno Scripts, Signing and Tests

## Summary

A request's `before-request` script builds whatever the API's signature rules need and applies the chosen case. Its `tests` script checks the response against what that case should return. Values that pass from one request to the next live in runtime variables, which are never written to disk.

## Rules

### Script placement

- Put scripts in the request's `runtime.scripts` list: `type: before-request` to build the request, `type: tests` to check the response, `type: after-response` only for work that is not a check.
- Keep each request's script self-contained, so the request works when sent alone. Copying a small helper (a timestamp, a signature) into two requests is better than a collection script that every request depends on.
- Scripts use `require` (CommonJS). ES `import` is not supported.

### Signing

- The script's first comment states the provider's signing formula in one line, such as `HMAC-SHA512 over "POST:<path>:<token>:<sha256 hex of the minified body>:<X-TIMESTAMP>"`, and names the request that must run first.
- Sign exactly the bytes that are sent: minify the body with `JSON.stringify`, hash that string, and send it with `req.setBody(minified)`.
- Set the signed headers in the script with `req.setHeader`. Keep a visible placeholder in the request's header list so a reader sees which headers the script owns: the value is `{{<HEADER-NAME>}}` (`X-SIGNATURE: {{X-SIGNATURE}}`), not free text such as `set by script`.
- Do the same for body fields the script fills (`"customerReference": "{{customerReference}}"`). The script parses the body, overwrites those fields, then signs. The placeholder is still a valid JSON string, and a reader can tell it is generated.
- A header whose value already exists as a runtime variable uses that variable (`Authorization: Bearer {{ACCESS_TOKEN}}`).
- Bruno checks variables before the script runs, so it may warn that a placeholder "could not be resolved". The script replaces it, so the warning is harmless. Say so in the guide.
- Read secrets with `bru.getProcessEnv` and stop with a clear message when one is missing:

```javascript
function requireProcessEnv(name) {
  const value = bru.getProcessEnv(name);
  if (!value) {
    throw new Error(name + " is not set: copy .env.sample to .env in the collection folder");
  }
  return value;
}
```

### Safe Mode and Developer Mode

- Safe Mode is Bruno's default. Its scripts cannot read files, and its inbuilt libraries include `crypto-js`, `jsonwebtoken`, `uuid` and `chai`. Use Safe Mode when they are enough: HMAC and SHA hashes work with `crypto-js`.
- Developer Mode allows `fs` and Node's own modules. RSA signing with a private key (`crypto.createSign("RSA-SHA256")`) and reading a key file need it.
- A collection that needs Developer Mode says so in its guide and in the CLI command (`--sandbox developer`).

### Choosing a case

- When a script sets signed headers, a hand edit to them is overwritten on the next send. Choose the case with an environment variable instead: `CASE_<service>`, defaulting to `positive`.
- The script keeps a table from case to expected result, applies the case's change after building the positive request, and stops on an unknown case with the list of valid ones.
- Each case name matches the name of the example that documents it.

```javascript
const testCase = bru.getEnvVar("CASE_73") || "positive";
const expectedByCase = {
  "positive": [200, "2007300", "Successful"],
  "invalid-signature": [401, "4017300", "Invalid X-SIGNATURE"],
};
if (!expectedByCase[testCase]) {
  throw new Error("Unknown CASE_73 " + testCase + ". Use one of: " + Object.keys(expectedByCase).join(", "));
}
// ... build and sign the positive request, then apply the case's change ...
bru.setVar("tokenCase", testCase);
bru.setVar("tokenExpected", JSON.stringify(expectedByCase[testCase]));
```

### Tests

- Every request has a `tests` script. A run must say pass or fail without anyone reading the response.
- Check the HTTP status. For SNAP APIs also check `responseCode` and `responseMessage`; check one or two fields of a successful body that prove the right record came back (an echoed ID, an amount).
- Name each test with the case and the expectation, so the runner's output reads as a report: `invalid-signature: HTTP 401`.

```javascript
const expected = JSON.parse(bru.getVar("tokenExpected"));
test(bru.getVar("tokenCase") + ": HTTP " + expected[0], function () {
  expect(res.getStatus()).to.equal(expected[0]);
});
test(bru.getVar("tokenCase") + ": " + expected[1] + " " + expected[2], function () {
  expect(res.getBody().responseCode).to.equal(expected[1]);
  expect(res.getBody().responseMessage).to.equal(expected[2]);
});
```

### Passing values between requests

- Use runtime variables: `bru.setVar(name, value)` and `bru.getVar(name)`, or `{{name}}` in a request. They live only while Bruno runs and are never written to disk. Store objects as JSON strings.
- Do not use `bru.setEnvVar` for a token, a signature or a body. In Bruno 4 it writes the value into the environment file, which is committed.
- A request that needs another request's output says so in its first comment and stops with a clear message when the value is missing.

### Unique values

- Generate IDs that must be unique per call (an external ID, a payment request ID) in the script, for example `"pay-" + Date.now().toString(36) + randomHex`, so a request can be sent again without editing it.

## Sources and raw notes

Pages read on 2026-12-03:

- [JavaScript API reference](https://docs.usebruno.com/testing/script/javascript-reference): `req.setHeader`, `req.deleteHeader`, `req.setBody` (before-request only), `req.getBody`, `res.getStatus`, `res.getBody`, `res.getHeader`, `bru.getProcessEnv`, and `bru.setEnvVar` persisting to disk in Bruno 4.
- [Runtime variables](https://docs.usebruno.com/variables/runtime-variables): they exist only during the runtime and are lost when the app closes.
- [JavaScript sandbox](https://docs.usebruno.com/get-started/configure/javascript-sandbox) and [inbuilt libraries](https://docs.usebruno.com/testing/script/inbuilt-libraries): Safe Mode has no filesystem access; `crypto-js` and `jsonwebtoken` are available in both modes. The docs do not say whether Node's built-in `crypto` works in Safe Mode, so the notes require Developer Mode for it.
- The `{{NAME}}` placeholders for script-set headers and body fields were adopted on 2026-12-09 from the BNI-Money-flow collection, replacing the literal `set by script`. They had not yet been run end to end against BNI.
- The case table and test naming are house style, used in `BNI-VA-Callback-Service` on 2026-12-03. Its scripts parse with `node --check`; they had not yet been run in Bruno on that date.

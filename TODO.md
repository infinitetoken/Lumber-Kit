# TODO

## Code review of the apps (2026-12-24)

This file is new. From the 2026-12-24 review of the eleven released apps: this is the share of it that lands in this package. Lumber's TODO.md has the app's half under "Code review (2026-12-24)". Found by reading code. Nothing was run on a device.

- **A non-string `message` goes into the payload as it is.** Fixed and released in 1.0.1 (2026-12-27): `buildLogPayload` always gives text for the message, `requestId` and `traceId`, and `contract/vectors.json` pins it (two new `payloads`, and a `messages` list for languages whose types allow it). Still to do:
  - Lumber-Node gets it by updating the kit, and needs its own release.
  - Lumber-Python, Lumber-Go and Lumber-PHP pass `requestId` and `traceId` through as given (Python the message too), so their contract tests will fail on the new vectors until they turn them into text. Lumber-Java and Lumber-DotNet already turn ids into text, but weren't run against the new vectors.

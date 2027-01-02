# API reference

The `httpmock` namespace provides an in-memory implementation of Blood’s `http.Client` and a service for arranging and checking calls.

## Mock and Control

`httpmock.Mock` is a layer that supplies `http.Client` and `httpmock.Control`. Each provider instance starts with empty queues and a fresh request history. Calls within a scope share that state.

Use these functions inside the scope. Each requires `httpmock.Control`.

| Function       | Result                                                                                                            |
| -------------- | ----------------------------------------------------------------------------------------------------------------- |
| `expect(rule)` | Register a copy of a `Rule`. Invalid rules appear in the report and never match.                                  |
| `requests()`   | Return a `Vec<http.ClientRequest>` of independent copies in dispatch order, including failed attempts and misses. |
| `report()`     | Return a `Report` snapshot without changing the provider.                                                         |
| `verify()`     | Succeed when `report().ok()` is true. Otherwise fail with `VerificationFailed`.                                   |

The shareable `Control` service exposes `register(rule)`, `history()`, and `snapshot()`. These correspond to `expect`, `requests`, and `report`. Verification reads a snapshot and leaves the queues intact. Leaving the scope does not run verification automatically. A call to `verify()` on an unused provider with no rules succeeds.

## Create a rule

Each constructor returns a `Rule`. A path matches any host and query. A path with a query matches the exact request target, including the order and encoding of parameters. An absolute HTTP or HTTPS URL matches the original URL byte for byte. See [target matching](guide.md#match-the-request-that-matters).

| Function                                  | Method                                           |
| ----------------------------------------- | ------------------------------------------------ |
| `get(target: str)`                        | GET                                              |
| `post(target: str)`                       | POST                                             |
| `route(method: http.Method, target: str)` | The supplied method, such as `.Put` or `.Delete` |

## Match headers and bodies

Each method consumes the rule and returns an updated `Rule`. Chain calls before registering the rule.

| Method                               | Requirement                                                                        |
| ------------------------------------ | ---------------------------------------------------------------------------------- |
| `with_header(name: str, value: str)` | At least one matching value for that header. Repeated calls add constraints.       |
| `with_body(body: str)`               | Exactly the UTF-8 bytes of the string. An empty string also matches an empty body. |
| `with_bytes(bytes: [u8])`            | Exactly the supplied bytes, including zero bytes.                                  |

Each required header is tested independently, with ASCII case-insensitive names and byte-exact values. Repeating the same header constraint can match one field twice. A new body matcher replaces the previous one. Omitting a body matcher accepts any body.

## Queue replies

Each method appends one reply and returns the updated `Rule`. Matching consumes replies in insertion order within each rule. The first matching rule with replies left wins. A request failure consumes its queued reply just like a successful response.

| Method                           | Effect                                                                               |
| -------------------------------- | ------------------------------------------------------------------------------------ |
| `reply(status: u16, body: str)`  | Return a UTF-8 body with no custom headers.                                          |
| `error(kind: http.RequestError)` | Fail before the response headers arrive.                                             |
| `respond(reply: http.StubReply)` | Append a complete reply, including custom headers, bytes, or a partial body failure. |

For `respond`, use `.Ok` with `status`, `headers`, and `body` for a complete response. Use `.Err` with `kind` for a request failure. Use `.BodyErr` with `status`, `headers`, `prefix`, and `kind` for a [failure after a body prefix](guide.md#close-a-failed-stream).

Registration rejects an empty queue, an invalid target or required header, or any response status outside 100 through 999. A rejected rule contributes one to `invalid`. Its replies do not count toward `unused`.

## Report and VerificationFailed

`VerificationFailed.report` contains the snapshot taken when verification failed. `Report.ok()` returns true when `unexpected`, `unused`, `invalid`, and `open_bodies` are all zero.

| Report field       | Meaning                                                                                                                          |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| `requests: u64`    | Total dispatches, including errors and unexpected calls.                                                                         |
| `unexpected: u64`  | Calls with invalid URLs or no matching reply left.                                                                               |
| `unused: u64`      | Remaining replies across valid rules.                                                                                            |
| `invalid: u64`     | Rejected rules.                                                                                                                  |
| `open_bodies: u64` | Streams awaiting `http.Client.close_body`.                                                                                       |
| `detail: str`      | First recorded invalid rule or unexpected request. Otherwise the first unused queue, an open stream warning, or an empty string. |

Rule and request numbers start at one. A malformed request URL produces `.InvalidUrl`. Other misses produce `.Transport`. Both appear as request errors and leave queued replies intact.

## Limits

The mock supplies a client only to callers that use the active provider. An inner live provider bypasses it.

The mock keeps request history in memory until the provider scope ends. Calling `requests()` makes another copy. Use `report().requests` when you need only the count.

The provider uses a mutex to record calls and select replies together. Concurrent calls receive replies in lock acquisition order. `http.Client.execute_all` processes each batch in input order, applies Blood’s response size budgets, and ignores `max_in_flight`.

For streaming, use a positive read size and close each handle in the scope that opened it. A foreign or closed handle produces an invalid body handle error. The provider models configured responses and failures. Test DNS, TLS, backpressure, and timing with a real transport.

## Inspect and narrow expectations

Use `rule.issue()` to check a complete expectation before registration. An invalid rule returns a short reason without field values. For a matcher without replies, use `rule.matches(request)` directly or `requests_for(rule)` inside a provider. The latter filters a copy of history in dispatch order, including misses and calls made after exhaustion. Both ignore replies.

- `without_query()` narrows a path to requests without a query delimiter.
- `has_header(name)` requires any value. `with_header_count(name, count)` counts individual fields, ignoring ASCII case and leaving comma-separated values intact. Use zero to require absence.
- Combine counts with `with_header` for exact values. Contradictory counts, excluded required names, and too many distinct required values fail registration.

Use `reply_bytes(status, bytes)` for binary fixtures and `interrupted(status, prefix, kind)` to fail after some response bytes. Both copy the supplied bytes when building the rule.

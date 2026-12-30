# HTTP mock

Test a Blood HTTP client without starting a server. Queue a different reply for each attempt and inspect the requests your code sent, including failed attempts.

## Run the tests

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a native compiler supported by Blood. From the repository root, fetch the pinned dependencies and run the suite.

```sh
blood pkg fetch
blood check --frozen
blood test --engine native --frozen
```

The initial package fetch needs access to the official dependencies. Mocked calls stay in the process.

## Install in a test package

Put `httpmock` in `test_deps`. This example also uses `schedule` to control retries. The `http` dependency requires the capabilities and transitive grants below, even for an in-memory provider.

Replace `file:///absolute/path/to/blood-http-mock` with your Git checkout URL and `YOUR_COMMIT` with the full commit ID from `git rev-parse HEAD`. Use a shared Git URL if other machines need to fetch this dependency.

```blood
Package {
    name: "examples"
    toolchain: "0.0.27"
    deps: [
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    ]
    test_deps: [
        Dep { name: "httpmock", source: .Git { url: "file:///absolute/path/to/blood-http-mock", rev: "YOUR_COMMIT" }, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "schedule", source: .Blood, caps: [.Clock] }
    ]
    grants: [
        Grant { via: ["http", "schedule"], source: .Blood, caps: [.Clock] }
        Grant { via: ["http", "tls"], source: .Blood, caps: [.Fs] }
        Grant { via: ["http", "tls.io"], source: .Blood, caps: [.Fs, .Net] }
    ]
}
```

Merge the entries into `package.blood`. In a workspace, set `toolchain` and `grants` in `workspace.blood`. Run `blood pkg lock` at the root and commit `package.lock`.

## Test a retry

Save the following test as `retry_tests.blood` in the `examples` package. Run `blood test --engine native`. The first call returns 503, the retry returns 200, and the test clock avoids waiting for a real timer.

```blood
namespace examples

test "retry a busy endpoint" {
    provide { httpmock.Mock, std.sys.Clock.Test } {
        httpmock.expect(httpmock.get("/books")
            .reply(503, "busy")
            .reply(200, "ready"))

        let req = http.ClientRequest.get("https://catalog.test/books")
        let retry = http.RetryConfig { schedule: schedule.recurs(1u64) }
        let res = http.execute_with_retry(req, retry)?
        assert res.status == 200u16
        assert httpmock.requests().len() == 2u64
        httpmock.verify()?
    }
}
```

`httpmock.Mock` provides `http.Client` and `httpmock.Control` in the same scope. Code that declares `needs { http.Client }` uses this provider. A client that installs its own live transport bypasses the mock.

## Match a request

Use `get(target)`, `post(target)`, or `route(method, target)`. The method always has to match. The target controls how much of the URL the rule compares.

| Target | Match |
| --- | --- |
| `/books` | Any host and query with exactly this path |
| `/books?page=2` | The path and query, including parameter order |
| `https://catalog.test/books` | The full URL, including the host and any query |

Inside a mock scope, use this rule to require a header and an exact text body.

```blood
httpmock.expect(httpmock.post("/items?x=1")
    .with_header("X-Mode", "test")
    .with_body("abc")
    .reply(201, "ok"))
```

Header names ignore ASCII case. At least one value for each required header must match exactly. Extra headers are allowed. Use `with_bytes(data)` for a binary payload. Both body matchers compare bytes, so whitespace and property order matter for JSON. Setting another body matcher replaces the previous one.

## Queue responses

Each rule owns a finite queue. Register more specific rules first. The first matching rule with a reply left consumes that reply. A miss leaves the queues intact, records an unexpected request, and returns a client error. The provider never forwards a miss to a server.

| Method | Effect |
| --- | --- |
| `reply(status, text)` | Append a UTF-8 response without custom headers. |
| `error(kind)` | Append an `http.RequestError` that occurs before response headers. |
| `respond(reply)` | Append an `http.StubReply`, including custom headers, bytes, or a failure after a body prefix. |

An empty reply queue at registration, an invalid target or header, or a status outside 100 to 999 makes a rule invalid. Registration records the error for verification and excludes that rule from matching.

## Verify calls

Call `httpmock.verify()?` before leaving each scope. It fails with `VerificationFailed` if a rule was invalid, a request was unexpected, a reply went unused, or a response handle stayed open. A later success cannot erase an earlier failure.

Use `httpmock.report()` for a snapshot. Check `report.ok()` or inspect `requests`, `unused`, `unexpected`, `invalid`, `open_bodies`, and `detail`. The detail identifies a problem without including payload values. If you use `http.Client.open` directly, close its body even when a read fails.

`httpmock.requests()` returns copies of the full requests in dispatch order. Use synthetic credentials and payloads. Request history includes headers, URLs, and bodies, and the provider keeps it until the scope ends.

## Concurrency and limits

Each provider starts with fresh state. Concurrent callers share a lock for request recording and reply selection. The lock determines which caller receives the next reply. Use distinct rules when the result must be independent of scheduling.

`execute_all` processes each batch in input order and ignores `max_in_flight`. It applies Blood's response size budgets. Use a live integration test for connection behavior, backpressure, or timing. The mock models failures you explicitly enqueue.

Version 0.1.0 targets Blood 0.0.27. Licensed under MIT.

# Testing guide

After [installing the test dependency](start.md#install-in-your-test-package), use one `provide { httpmock.Mock }` scope per scenario. Register expectations before the call, inspect the result, and verify the scope while the provider is still active.

## Match the request that matters

A rule always checks the HTTP method. Pick a target based on which part of the URL your test needs to protect.

| Target                       | What the rule checks                                             |
| ---------------------------- | ---------------------------------------------------------------- |
| `/books`                     | The exact path on any host, with or without a query              |
| `/books?draft=1`             | The exact path and query, including parameter order and encoding |
| `https://catalog.test/books` | The full original URL, including the scheme and host             |

Use an absolute URL to catch requests sent to the wrong host. Register the most specific rule first. For example, register `/books?draft=1` before `/books`. Otherwise a draft request can consume the general reply and leave the draft reply unused. The mock selects the first matching rule that still has a reply. To enforce the order of requests to different paths, compare the entries returned by `requests()`. Verification alone checks consumption, regardless of order.

This test checks the query, a required header, and the complete body. It also compares the recorded request with the one the client sent.

```blood
namespace examples

test "check a book submission" {
    provide { httpmock.Mock } {
        httpmock.expect(httpmock.post("/books?draft=1")
            .with_header("X-Mode", "test")
            .with_body("Dune")
            .reply(201, "created"))

        let req = http.ClientRequest.post("https://catalog.test/books?draft=1")
            .with_header("x-mode", "test")?
            .with_text_body("Dune")
        assert http.Client.execute(req)?.status == 201u16
        let seen = httpmock.requests()
        assert seen.len() == 1u64 && seen[0] == req
        httpmock.verify()?
    }
}
```

Header names ignore ASCII case. For each required header, at least one value must match exactly. Extra headers are allowed. Body matching compares bytes, so JSON whitespace and property order matter. Use `with_bytes` for binary payloads.

## Check a retry

Queue the failure and the successful response on the same rule. Provide a test clock and allow one retry. Checking the attempt count catches a client that skips the retry or sends an extra request.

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
        assert res.text()? == "ready"
        assert httpmock.requests().len() == 2u64
        httpmock.verify()?
    }
}
```

Each matching request consumes one reply, even if that reply is an error. If the queue runs out and no other rule matches, the mock records an unexpected request.

## Simulate a connection failure

Use `error` for a failure before the client receives response headers. This example checks that the caller observes a timeout during the connection phase.

```blood
namespace examples

test "handle a connection timeout" {
    provide { httpmock.Mock } {
        httpmock.expect(httpmock.get("/books")
            .error(.Timeout { phase: .Connect }))
        let result = try http.Client.get("https://catalog.test/books")
        assert result is .Err(.Request { kind: .Timeout { phase: .Connect }, .. })
        assert httpmock.report().requests == 1u64
        httpmock.verify()?
    }
}
```

A configured failure counts as a matched request, so `verify()` still succeeds. The mock returns the error immediately. Use an integration test to measure how long a real connection takes to time out.

## Close a failed stream

Use `respond` with `.BodyErr` when a client needs to handle an interrupted download. The client gets a successful status and three bytes. Its next read reports the failure.

```blood
namespace examples

test "detect a truncated body and close the stream" {
    provide { httpmock.Mock } {
        httpmock.expect(httpmock.get("/sample").respond(.BodyErr {
            status: 200,
            prefix: std.bytes.of_str("abc"),
            kind: .BodyRead { detail: "truncated" },
        }))

        let req = http.ClientRequest.get("https://catalog.test/sample")
        let head = http.Client.open(req)?
        let (status, _, body) = http.OpenedResponse.into_parts(move head)
        let first = try http.Client.read_body(mut body, 8)
        let last = try http.Client.read_body(mut body, 8)
        http.Client.close_body(move body)?

        assert status == 200u16
        let assert .Ok(chunk) = first
        assert std.bytes.eq(chunk.data.view_of(), "abc") && !chunk.done
        assert last is .Err(.Request { kind: .BodyRead { .. }, .. })
        httpmock.verify()?
    }
}
```

Capture each read with `try` so you can close the handle before inspecting the results. Closing a body releases the stream even if the last read failed. When you only need the buffered response, use `http.Client.get` or `http.Client.execute`.

## Diagnose a missed rule

An unexpected request leaves the reply queue unchanged. This test intentionally requests the wrong path and checks the resulting verification failure.

```blood
namespace examples

test "diagnose an unexpected request" {
    provide { httpmock.Mock } {
        httpmock.expect(httpmock.get("/books").reply(200, "Dune"))
        assert (try http.Client.get("/authors")) is .Err(_)
        let assert .Err(problem) = try httpmock.verify()
        assert problem.report.unexpected == 1u64
        assert problem.report.unused == 1u64
        assert problem.report.detail.contains("rule 1")
    }
}
```

Use `report().detail` to identify the closest rule and the reason for the mismatch. A later match can consume the remaining reply, but the earlier unexpected request still counts.

## Read the verification report

Verification checks how your code used the mock. It can pass after an expected timeout or fail after a 200 response if a reply remains unused. Use the [report fields](api.md#report-and-verificationfailed) to decide what to fix.

| Nonzero count | What to check                                                                                        |
| ------------- | ---------------------------------------------------------------------------------------------------- |
| `invalid`     | Give each rule at least one reply and check the target, header syntax, and status.                   |
| `unexpected`  | Compare the recorded method, URL, headers, and body with the nearest rule. Check for an extra retry. |
| `unused`      | Check for a skipped call or a broader rule registered first.                                         |
| `open_bodies` | Close the handle returned by `open` on both success and failure.                                     |

Neither `report()` nor `verify()` clears queues or history. If you only need a count, use `report().requests` to avoid copying every recorded body.

## Keep tests isolated

The mock supplies `http.Client` to code that declares `needs { http.Client }`. A function that installs its own live provider bypasses the mock. Keep transport selection outside the code under test.

Use synthetic URLs, credentials, and bodies. The request log contains full copies of the requests until the scope ends. The diagnostic summary omits payload values, but client errors can include a URL.

Concurrent calls share the same queues. Give each caller a distinct matching rule when your assertions depend on which response it receives.

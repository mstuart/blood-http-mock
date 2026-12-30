# blood-http-mock

[![Blood checks](https://github.com/mstuart/blood-http-mock/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/mstuart/blood-http-mock/actions/workflows/check.yml)

Test how your Blood client handles a busy server, a timeout, or a download that stops halfway through. Queue replies for `http.Client`, inspect every attempt, and check that your code used exactly the replies you expected.

[Install](#install-in-a-test-package) · [Get started](docs/pages/start.md) · [Testing guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](#run-all-examples)

## Test a retry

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

The mock returns 503, then 200. `schedule.recurs(1u64)` permits one immediate retry. The test clock supplies the clock the retry client requires. If the client stops after the first call, the second reply remains unused. A third attempt fails because the queue is empty.

## Install in a test package

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a native compiler supported by Blood. In a new directory, run `git init` and save this [manifest](examples/package.blood) as `package.blood`. In an existing package, merge the dependencies and grants by name.

```text
Package {
    name: "examples"
    toolchain: "0.0.27"
    caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler]
    deps: [
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    ]
    test_deps: [
        Dep { name: "httpmock", source: .Git { url: "https://github.com/mstuart/blood-http-mock.git", rev: "4f32e12bca8b8b48df2c7918c2e5726f07690192" }, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "schedule", source: .Blood, caps: [.Clock] }
    ]
    grants: [
        Grant { via: ["http", "schedule"], source: .Blood, caps: [.Clock] }
        Grant { via: ["http", "tls"], source: .Blood, caps: [.Fs] }
        Grant { via: ["http", "tls.io"], source: .Blood, caps: [.Fs, .Net] }
    ]
}
```

Keep `httpmock` in `test_deps`. Only the retry example needs a direct dependency on `schedule`. The official [HTTP package](https://github.com/anomalyco/blood/blob/v0.0.27/pkg/http/package.blood) requires the listed capabilities and grants even when you use an in-memory provider. In a workspace, put `toolchain` and `grants` in `workspace.blood`.

Save [the retry test](examples/retry_tests.blood) as `retry_tests.blood` next to the manifest. If your package sets `src`, use that directory. Change `namespace examples` to match your package. Run these commands at the package root.

```sh
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

The first run fetches dependencies from GitHub. Commit the manifest and `package.lock` together. You can then rerun these in-memory tests with `blood test --engine native --frozen --offline`.

The [official HTTP package](https://github.com/anomalyco/blood/blob/v0.0.27/pkg/http/README.md) warns that its TLS and cryptography are pre-alpha and unaudited. Don't use them in production.

## Run all examples

From the repository root, run the [example project](examples/) with its [pinned dependencies](examples/package.blood). The first run needs GitHub access.

```sh
cd examples
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=6` and `failed=0`. To test local changes, return to the repository root and run `bash scripts/check-examples.sh`.

## Verify calls

Use one `provide { httpmock.Mock }` scope per test. Code that declares `needs { http.Client }` receives the mock from that scope. A function that installs its own live provider can still send a real request.

- Pick a [request matcher](docs/pages/guide.md#match-the-request-that-matters) that catches the mistakes you care about. A path like `/books` ignores the host and query. An absolute URL checks the entire original URL.
- Register specific rules first. Each request consumes one reply from the first matching rule with a reply left. Separate rules can match in any order. Use `requests()` to assert call order.
- Use [`error`](examples/timeout_tests.blood) for a failure before headers or [`respond` with `.BodyErr`](examples/stream_tests.blood) for a partial download. Close the response body even after a failed read.

Call `httpmock.verify()?` before leaving the scope. It detects invalid rules, missed requests, unused replies, and unclosed bodies. [Inspect the report](examples/report_tests.blood) for a count and the first problem. The full history includes URLs, credentials, and payloads, so use synthetic data.

The mock runs in memory and returns configured failures immediately. Use a real transport to measure timing or test DNS and TLS.

## Verify the package

To check local changes, run these commands from the library root.

```sh
blood pkg fetch
blood check --frozen
blood lint
blood test --engine native --frozen
bash scripts/check-examples.sh
```

The script tests a snapshot of the working source with a fresh package cache. It needs Git access to Blood's official packages.

## Build the docs

Use Node.js 24, npm, and Info-ZIP. Run these commands from the repository root.

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

Open `localhost:4175` in your browser. To use an installed Chromium, set `CHROMIUM_PATH` to its executable and skip the browser installation.

## License

[MIT](LICENSE) © 2026 mstuart.

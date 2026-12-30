# blood-http-mock

Test a Blood HTTP client without starting a server. Queue a different reply for each attempt and inspect the requests your code sent, including failed attempts.

[Get started](docs/pages/start.md) · [Testing guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](examples/)

## Verify the package

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a native compiler supported by Blood. Run these commands from the repository root.

```sh
blood pkg fetch
blood check --frozen
blood test --engine native --frozen
bash scripts/check-examples.sh
```

The first fetch needs access to the official packages. The script runs all six examples in a temporary consumer project against a snapshot of the working sources. The mocked calls stay in the process.

## Test a retry

The first request receives a 503 response. The client retries once and receives 200. The test checks the final body and the number of requests.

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

`httpmock.Mock` provides `http.Client` and `httpmock.Control` in the same scope. Use it with code that declares `needs { http.Client }`. A client that installs its own live provider bypasses the mock.

## Install in a test package

Create an empty directory and save this manifest as `package.blood`. For an existing package, merge the dependencies and grants. Keep `httpmock` in `test_deps`. The retry example also needs `schedule`.

```blood
Package {
    name: "examples"
    toolchain: "0.0.27"
    caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler]
    deps: [
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    ]
    test_deps: [
        Dep { name: "httpmock", source: .Git { url: "https://github.com/mstuart/blood-http-mock.git", rev: "584e5d3cb331bef85b9878bda0d752f4101713d4" }, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "schedule", source: .Blood, caps: [.Clock] }
    ]
    grants: [
        Grant { via: ["http", "schedule"], source: .Blood, caps: [.Clock] }
        Grant { via: ["http", "tls"], source: .Blood, caps: [.Fs] }
        Grant { via: ["http", "tls.io"], source: .Blood, caps: [.Fs, .Net] }
    ]
}
```

Save the retry test as `retry_tests.blood` next to the manifest. In an existing package, use the package’s source directory and namespace. In a workspace, set `toolchain` and `grants` in `workspace.blood`.

```sh
blood pkg lock
blood test --engine native --frozen
```

Commit the manifest and `package.lock` together. For a local checkout, replace the GitHub URL with `file:///absolute/path/to/blood-http-mock` and set `rev` to the output of `git -C /absolute/path/to/blood-http-mock rev-parse HEAD`. Run `blood pkg lock` again. See [local setup](docs/pages/start.md#use-a-local-checkout) for source archives.

## Verify calls

The first matching rule with a reply left wins. Register specific rules before broad ones. An unexpected request fails without reaching a server or consuming a reply.

Call `httpmock.verify()?` before leaving each scope. It checks for invalid rules, unexpected requests, unused replies, and unclosed response bodies. Use `httpmock.report()` for counts and a diagnostic, or `httpmock.requests()` for the full request history. Use synthetic credentials and payloads.

See the [testing guide](docs/pages/guide.md) for body matching, timeouts, failed streams, and troubleshooting. The [API reference](docs/pages/api.md) covers all methods and concurrency behavior.

## Build the docs

Use Node.js 24, npm, and Info-ZIP’s `zip` command.

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

Open [the local site](http://127.0.0.1:4175). To use an installed Chromium, set `CHROMIUM_PATH` to its executable and skip the browser installation. `npm run check` runs Ultracite with Biome. `npm run format` applies fixes. `npm run build` writes the static site and both download archives to `docs/dist/`.

## License

[MIT](LICENSE) © 2026 mstuart.

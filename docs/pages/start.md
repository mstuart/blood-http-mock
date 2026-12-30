# Get started

Test a client that reads a catalog. The mock provides one response for `GET /books` and records the request. Verification catches a skipped call even if the test never inspects a response.

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a native compiler supported by Blood. The first install needs GitHub access.

## Run the examples

To run all six tests, extract the examples archive into an empty directory. Run `git init` next to its `package.blood` file, then run the commands below. Use the library source archive if you're [testing changes to the mock](#test-a-local-change).

<!-- download -->

```sh
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect six passing tests. The fixtures run in memory. Once the dependencies are cached, rerun the tests with `blood test --engine native --frozen --offline`.

The [official HTTP package](https://github.com/anomalyco/blood/blob/v0.0.27/pkg/http/README.md) warns that its TLS and cryptography are pre-alpha and unaudited. Don't use them in production.

## Install in your test package

In a fresh directory, run `git init` and save the following as `package.blood`. For an existing application, merge the dependencies and grants by name.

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

## Verify your first request

Save `get_tests.blood` beside the manifest. If the package sets `src`, use that directory. Change `namespace examples` to match the package name.

```blood
namespace examples

test "read the catalog" {
    provide { httpmock.Mock } {
        httpmock.expect(httpmock.get("/books").reply(200, "Dune"))
        let res = http.Client.get("https://catalog.test/books")?
        assert res.status == 200u16
        assert res.text()? == "Dune"
        httpmock.verify()?
    }
}
```

From the package root, run the same lock, check, and test commands as above. Commit `package.blood` and `package.lock` together. The response assertions check what the client received. `verify()` also checks that the provider consumed the queued reply.

To see how verification catches a mistake, change the rule's path to `/authors`. The call to `/books` now fails before verification. The [missed rule example](guide.md#diagnose-a-missed-rule) catches that error so it can inspect the report.

## Use a local checkout

For development, clone [blood-http-mock](https://github.com/mstuart/blood-http-mock) and keep the public dependency in your application. The repository's example script tests local changes without editing your application's manifest.

## Test a local change

Run `bash scripts/check-examples.sh` at the library root. The script snapshots the working sources in a temporary Git repository, points the examples at that snapshot, and runs them with a fresh package cache.

See the [testing guide](guide.md) for retries and interrupted downloads, and the [API reference](api.md) for all rule methods and report fields.

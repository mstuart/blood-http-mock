# Get started

Test a Blood HTTP client without starting a server. Queue a reply, call the client, and verify that it used the reply exactly once.

<!-- download -->

## Run the examples

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. Extract the examples archive into an empty directory. Run these commands next to its `package.blood` file.

```sh
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect six passing tests. The first command needs access to the mock and the official Blood packages. The tests send requests to an in-memory provider.

## Install in your test package

Save the following manifest as `package.blood` in a new directory, or merge the dependencies into your existing manifest. It pins [blood-http-mock](https://github.com/mstuart/blood-http-mock) to a specific Git commit.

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

Keep `httpmock` in `test_deps`. The retry example also uses `schedule`. The official `http` package requires the listed capabilities and grants even when you supply an in-memory client. In a workspace, put `toolchain` and `grants` in `workspace.blood`.

Run `blood pkg lock` at your package or workspace root. Commit the manifest and `package.lock` together.

## Verify your first request

Save this test as `get_tests.blood` in your package’s source directory. Change `namespace examples` to match your package name if needed.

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

Run `blood test --engine native --frozen`. The test checks both the response and the expectation. Removing the client call would leave an unused reply and cause verification to fail.

## Use a local checkout

For local development, get the full commit ID from the library checkout.

```sh
git -C /absolute/path/to/blood-http-mock rev-parse HEAD
```

In the `httpmock` dependency, replace the GitHub URL with `file:///absolute/path/to/blood-http-mock`. Set `rev` to the commit ID and run `blood pkg lock` again. Use an absolute path without spaces. Other machines need access to the same revision.

If you downloaded the source archive, first create a Git checkout from the extracted library directory.

```sh
git init -b main
git add -- src package.blood package.lock LICENSE
git commit -m "Import blood-http-mock 0.1.0"
```

## Test a local change

Run `bash scripts/check-examples.sh` from the library root. The script snapshots the working library source in a temporary Git repository and runs all six examples in a fresh consumer package. It uses separate caches and a temporary home directory.

See the [testing guide](guide.md) for request matching and retries. See the [API reference](api.md) for all rule methods and report fields.

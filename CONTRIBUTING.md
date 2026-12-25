# Contributing to jailbreakit

We welcome documentation fixes, reproducible bug reports, and test results from authorized iOS labs. Read the [security policy](SECURITY.md) before posting.

## Report a problem

- [File a bug report](https://github.com/Waariss/jailbreakit/issues/new?template=bug_report.yml) with the smallest example that shows the problem.
- [Share a device report](https://github.com/Waariss/jailbreakit/issues/new?template=device_report.yml) for a specific check. See [test coverage](docs/TESTING.md) for how results are recorded.
- Follow [responsible disclosure](SECURITY.md#responsible-disclosure) for security issues. Keep sensitive details out of public issues and pull requests.

Remove account details, credentials, device identifiers, private paths, and client information from logs and screenshots. Use synthetic values in fixtures.

## Submit a change

Keep each pull request focused on one change. Explain the behavior before and after, and list the checks you ran. For documentation changes, preview the Markdown and follow any changed links.

For Go changes, use the toolchain specified in [go.mod](go.mod). Add a regression test for a bug fix where practical. Run these checks from the repository root.

```sh
gofmt -l .
go test ./...
go vet ./...
go build ./cmd/jailbreakit
```

The first command should print no filenames. The [CI workflow](.github/workflows/ci.yml) also checks an installation outside the source directory. If you tested on hardware, state which checks ran and which were skipped.

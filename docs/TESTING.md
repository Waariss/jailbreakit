# Test coverage

[Project overview](../README.md) · [Contributing](../CONTRIBUTING.md)

## What the checks cover

| Environment | Evidence | Scope |
| --- | --- | --- |
| Ubuntu GitHub runner | [CI workflow](../.github/workflows/ci.yml) and [runs](https://github.com/Waariss/jailbreakit/actions/workflows/ci.yml) | Formatting, unit tests, vet, build, and a clean install followed by `version`, `--help`, and `doctor` |
| macOS and Linux, amd64 and arm64 | [Release workflow](../.github/workflows/release.yml) | Build targets. A published binary alone does not establish hardware compatibility. |
| iPhone X on iOS 16.7.10 | [Example output](../examples/lab-check-output.txt) | Illustrates the report format. The sample skips the device-side Frida check. |

## Physical device reports

No verified physical device runs are recorded in this table yet. A device appearing in the metadata or an example does not establish that a particular release works on it.

[Submit a device report](https://github.com/Waariss/jailbreakit/issues/new?template=device_report.yml) for an authorized test. Include the CLI version, host OS and architecture, device model and iOS version, check performed, and observed result. Mark skipped checks explicitly and remove identifiers and private paths.

For each reviewed report, add a row below with a link to the redacted evidence. Keep outcomes specific to each check. Successful device detection says nothing about other checks.

| CLI version | Host | Device and iOS | Check | Result | Evidence |
| --- | --- | --- | --- | --- | --- |

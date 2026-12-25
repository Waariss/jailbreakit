<h1 align="center">jailbreakit</h1>

<p align="center">
  <a href="https://github.com/Waariss/jailbreakit/actions/workflows/ci.yml"><img src="https://github.com/Waariss/jailbreakit/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/Waariss/jailbreakit/actions/workflows/release.yml"><img src="https://github.com/Waariss/jailbreakit/actions/workflows/release.yml/badge.svg" alt="Release"></a>
  <a href="https://github.com/Waariss/jailbreakit/releases"><img src="https://img.shields.io/github/v/release/Waariss/jailbreakit?label=version" alt="Version"></a>
</p>

<p align="center">
  <img src="media/jailbreakit.png" width="22%" alt="jailbreakit logo">
</p>

**Check your iOS pentest lab before you start testing.** `jailbreakit` is a Go CLI for macOS and Linux. It identifies a connected iPhone, flags missing tools, and saves a readiness report in Markdown or JSON.

Use it only on devices and apps you own or have explicit permission to assess. Read the [security policy](SECURITY.md) and [device risks](docs/USAGE.md#disclaimer) before making changes.

## Quick start

On macOS, install with Homebrew. For Linux or a source build, see [installation options](docs/USAGE.md#install).

```sh
brew install waariss/tap/jailbreakit
```

Check the installed version and host dependencies. Connect an authorized iPhone for device details.

```sh
jailbreakit version
jailbreakit doctor
jailbreakit lab-check
```

### What the result means

Excerpt from the [sample lab check](examples/lab-check-output.txt) with some lines omitted.

```text
Lab readiness
[+] Device: iPhone X (iPhone10,6), A11, iOS 16.7.10
[!] Host tools: incomplete (7/10)
[!] IPA install: incomplete (4/6)
[+] Frida host: ready (3/3)
[>] Frida device: skipped (use lab-check --device)
```

In this example, the host has all three Frida and Objection tools. The device check was skipped, so Frida connectivity is still unknown. A missing optional tool only matters if your workflow needs it.

## Choose a task

| Goal | Command | Example or guide |
| --- | --- | --- |
| Check the tools on your computer | `jailbreakit doctor` | [Requirements](docs/USAGE.md#requirements) |
| Identify a connected iPhone | `jailbreakit detect` | [Platform support](docs/USAGE.md#platform-support) |
| Review lab readiness | `jailbreakit lab-check` | [Full output](examples/lab-check-output.txt) |
| Check Frida and Objection on the host | `jailbreakit frida-check` | [Sample check](examples/frida-check-output.txt) |
| Save a report for your notes | `jailbreakit evidence --format json --out lab-evidence.json` | [JSON](examples/evidence-report.json) |
| Print a report in Markdown | `jailbreakit evidence --format markdown` | [Markdown](examples/evidence-report.md) |

Review reports before sharing. They can contain local paths and device metadata.

## Documentation

- [User guide](docs/USAGE.md) covers installation, commands, local IPA installation, and troubleshooting notes.
- [Test coverage](docs/TESTING.md) explains which checks run in CI and how to submit a device report.
- [MASTG-style use cases](docs/MASTG-POSITIONING.md) explain the project's scope. This is an independent project with no OWASP affiliation or endorsement.
- [Releases](https://github.com/Waariss/jailbreakit/releases) include macOS and Linux binaries and checksums.

[Contribute](CONTRIBUTING.md) · [Report a security issue](SECURITY.md#responsible-disclosure) · [Cite this project](CITATION.cff) · [MIT license](LICENSE) · [Credits](docs/USAGE.md#credits)

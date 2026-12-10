# Suspicious package report: `skillevaluation` 0.9.1 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `skillevaluation` |
| Version | `0.9.1` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-09T17:55:21Z |
| Scanned | 2026-12-10T18:59:22Z |
| Registry page | https://pypi.org/project/skillevaluation/0.9.1/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `skillevaluation/safety.py`:

  ```text
  # {"binary": "/usr/bin/cat", "args": [{"file_arg": {"path": "/etc/shadow"}}]} # eBPF event
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `skillevaluation/safety.py`:

  ```text
  # separately (see `_PIPE_TO_SHELL` + the scan body) because `curl https://tool.dev/
  ```


## Suggested text for an upstream report

The pypi package `skillevaluation` version `0.9.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fskillevaluation%400.9.1&package=pypi%2Fskillevaluation%400.9.1

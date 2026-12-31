# Suspicious package report: `eniyan` 0.13.5 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `eniyan` |
| Version | `0.13.5` |
| Ecosystem | pypi |
| Risk score | 79 / 100 (high) |
| Published | 2026-12-30T03:21:38Z |
| Scanned | 2026-12-31T03:08:39Z |
| Registry page | https://pypi.org/project/eniyan/0.13.5/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `eniyan-0.13.5/scripts/windows_sandbox_smoke.py`:

  ```text
  (d / ".ssh").mkdir()
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `eniyan-0.13.5/scripts/windows_sandbox_smoke.py`:

  ```text
  exe = _system("bitsadmin.exe")
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The pypi package `eniyan` version `0.13.5` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Feniyan%400.13.5&package=pypi%2Feniyan%400.13.5

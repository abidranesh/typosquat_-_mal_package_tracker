# Suspicious package report: `commontraces` 0.4.5 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `commontraces` |
| Version | `0.4.5` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-21T04:34:23Z |
| Scanned | 2026-12-22T04:24:56Z |
| Registry page | https://pypi.org/project/commontraces/0.4.5/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `commontraces.py`:

  ```text
  for ln in open(os.path.join(HOME, ".ssh", "config"), encoding="utf-8", errors="replace"):
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `commontraces.py`:

  ```text
  with urllib.request.urlopen(req, timeout=30) as r:
  ```


## Suggested text for an upstream report

The pypi package `commontraces` version `0.4.5` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fcommontraces%400.4.5&package=pypi%2Fcommontraces%400.4.5

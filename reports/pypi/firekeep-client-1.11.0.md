# Suspicious package report: `firekeep-client` 1.11.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `firekeep-client` |
| Version | `1.11.0` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-23T15:33:25Z |
| Scanned | 2026-12-24T13:42:21Z |
| Registry page | https://pypi.org/project/firekeep-client/1.11.0/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `firekeep_client/backups.py`:

  ```text
  one) offering `../../.ssh/authorized_keys` must get an error, not a write."""
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `firekeep_client/updater.py`:

  ```text
  with urllib.request.urlopen(url, timeout=timeout, context=ctx) as resp: # noqa: S310
  ```


## Suggested text for an upstream report

The pypi package `firekeep-client` version `1.11.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Ffirekeep-client%401.11.0&package=pypi%2Ffirekeep-client%401.11.0

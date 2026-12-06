# Suspicious package report: `progon` 0.17.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `progon` |
| Version | `0.17.0` |
| Ecosystem | pypi |
| Risk score | 72 / 100 (high) |
| Published | 2026-12-05T12:46:52Z |
| Scanned | 2026-12-06T21:26:20Z |
| Registry page | https://pypi.org/project/progon/0.17.0/ |
| Possibly imitating | `proglog` |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `progon/script.py`:

  ```text
  # host in $HOME/.npmrc (npm looks credentials up by the registry URL and its parent paths, so the host covers them).
  ```

- **new-publisher-similar-name** (medium, +20): Recently created package from a publisher with little history, with a name similar to popular package 'proglog'.
- **typosquat** (low, +12): Name is 2 edit(s) from popular package 'proglog' (two edits apart).

## Suggested text for an upstream report

The pypi package `progon` version `0.17.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Recently created package from a publisher with little history, with a name similar to popular package 'proglog'.
- Name is 2 edit(s) from popular package 'proglog' (two edits apart).

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fprogon%400.17.0&package=pypi%2Fprogon%400.17.0

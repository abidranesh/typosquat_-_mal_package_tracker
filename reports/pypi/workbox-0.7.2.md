# Suspicious package report: `workbox` 0.7.2 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `workbox` |
| Version | `0.7.2` |
| Ecosystem | pypi |
| Risk score | 76 / 100 (high) |
| Published | 2026-12-04T17:13:31Z |
| Scanned | 2026-12-05T22:52:05Z |
| Registry page | https://pypi.org/project/workbox/0.7.2/ |
| Possibly imitating | `workos` |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `workbox/cli.py`:

  ```text
  SSH_CONFIG = Path.home() / ".ssh" / "config"
  ```

- **new-publisher-similar-name** (medium, +20): Recently created package from a publisher with little history, with a name similar to popular package 'workos'.
- **typosquat** (low, +12): Name is 2 edit(s) from popular package 'workos' (two edits apart).
- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The pypi package `workbox` version `0.7.2` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Recently created package from a publisher with little history, with a name similar to popular package 'workos'.
- Name is 2 edit(s) from popular package 'workos' (two edits apart).
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fworkbox%400.7.2&package=pypi%2Fworkbox%400.7.2

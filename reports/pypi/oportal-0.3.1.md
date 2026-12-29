# Suspicious package report: `oportal` 0.3.1 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `oportal` |
| Version | `0.3.1` |
| Ecosystem | pypi |
| Risk score | 70 / 100 (high) |
| Published | 2026-12-28T05:07:56Z |
| Scanned | 2026-12-29T04:02:29Z |
| Registry page | https://pypi.org/project/oportal/0.3.1/ |
| Possibly imitating | `portal` |

## Indicators

- **typosquat** (medium, +25): Name is 1 edit(s) from popular package 'portal' (one extra character).
- **repo-impersonation** (medium, +25): Repository URL points at a repo named 'portal', matching popular package 'portal' rather than this package.
- **new-publisher-similar-name** (medium, +20): Recently created package from a publisher with little history, with a name similar to popular package 'portal'.

## Suggested text for an upstream report

The pypi package `oportal` version `0.3.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Name is 1 edit(s) from popular package 'portal' (one extra character).
- Repository URL points at a repo named 'portal', matching popular package 'portal' rather than this package.
- Recently created package from a publisher with little history, with a name similar to popular package 'portal'.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Foportal%400.3.1&package=pypi%2Foportal%400.3.1

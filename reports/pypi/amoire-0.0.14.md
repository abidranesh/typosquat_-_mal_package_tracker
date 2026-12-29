# Suspicious package report: `amoire` 0.0.14 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `amoire` |
| Version | `0.0.14` |
| Ecosystem | pypi |
| Risk score | 71 / 100 (high) |
| Published | 2026-12-28T04:54:14Z |
| Scanned | 2026-12-29T04:02:29Z |
| Registry page | https://pypi.org/project/amoire/0.0.14/ |
| Possibly imitating | `aioice` |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `amoire-0.0.14/install.sh`:

  ```text
  # Usage: curl -fsSL https://raw.githubusercontent.com/hadongz/amoire/master/install.sh | sh
  ```

- **new-publisher-similar-name** (medium, +20): Recently created package from a publisher with little history, with a name similar to popular package 'aioice'.
- **typosquat** (low, +12): Name is 2 edit(s) from popular package 'aioice' (two edits apart).
- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The pypi package `amoire` version `0.0.14` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- Recently created package from a publisher with little history, with a name similar to popular package 'aioice'.
- Name is 2 edit(s) from popular package 'aioice' (two edits apart).
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Famoire%400.0.14&package=pypi%2Famoire%400.0.14

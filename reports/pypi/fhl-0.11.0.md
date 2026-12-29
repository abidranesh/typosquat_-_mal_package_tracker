# Suspicious package report: `fhl` 0.11.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `fhl` |
| Version | `0.11.0` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-28T20:18:48Z |
| Scanned | 2026-12-29T20:18:32Z |
| Registry page | https://pypi.org/project/fhl/0.11.0/ |

## Indicators

- **unsafe-archive** (high, +40): Archive contains absolute or parent-directory paths and was not unpacked.

  Evidence in `(archive)`:

  ```text
  unsafe: link escapes archive: 'fhl-0.11.0/src/fhl/data/skills/fhl-config/config.md' -> '../../../../../docs/config.md'
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `fhl/cli.py`:

  ```text
  "curl -LsSf https://raw.githubusercontent.com/tds333/fhl/main/install.sh | sh",
  ```


## Suggested text for an upstream report

The pypi package `fhl` version `0.11.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Archive contains absolute or parent-directory paths and was not unpacked.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Ffhl%400.11.0&package=pypi%2Ffhl%400.11.0

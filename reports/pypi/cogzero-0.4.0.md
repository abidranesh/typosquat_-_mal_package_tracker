# Suspicious package report: `cogzero` 0.4.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `cogzero` |
| Version | `0.4.0` |
| Ecosystem | pypi |
| Risk score | 84 / 100 (high) |
| Published | 2026-12-08T11:36:44Z |
| Scanned | 2026-12-09T12:40:35Z |
| Registry page | https://pypi.org/project/cogzero/0.4.0/ |
| Possibly imitating | `logzero` |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `cogzero_cli/tool_install.py`:

  ```text
  "curl -LsSf https://astral.sh/uv/install.sh | sh"
  ```

- **typosquat** (medium, +25): Name is 1 edit(s) from popular package 'logzero' (one character substituted).
- **new-publisher-similar-name** (medium, +20): Recently created package from a publisher with little history, with a name similar to popular package 'logzero'.
- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The pypi package `cogzero` version `0.4.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- Name is 1 edit(s) from popular package 'logzero' (one character substituted).
- Recently created package from a publisher with little history, with a name similar to popular package 'logzero'.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fcogzero%400.4.0&package=pypi%2Fcogzero%400.4.0

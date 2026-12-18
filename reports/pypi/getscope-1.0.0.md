# Suspicious package report: `getscope` 1.0.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `getscope` |
| Version | `1.0.0` |
| Ecosystem | pypi |
| Risk score | 100 / 100 (high) |
| Published | 2026-12-17T19:16:31Z |
| Scanned | 2026-12-18T21:06:42Z |
| Registry page | https://pypi.org/project/getscope/1.0.0/ |
| Possibly imitating | `descope` |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `getscope-1.0.0/scripts/export_readme_screenshots.py`:

  ```text
  (home / ".ssh").mkdir()
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `getscope-1.0.0/scripts/install.sh`:

  ```text
  # curl -fsSL https://raw.githubusercontent.com/BeqaKs/Scope/main/scripts/install.sh | bash
  ```

- **new-publisher-similar-name** (medium, +20): Recently created package from a publisher with little history, with a name similar to popular package 'descope'.
- **typosquat** (low, +12): Name is 2 edit(s) from popular package 'descope' (two edits apart).

## Suggested text for an upstream report

The pypi package `getscope` version `1.0.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Recently created package from a publisher with little history, with a name similar to popular package 'descope'.
- Name is 2 edit(s) from popular package 'descope' (two edits apart).

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fgetscope%401.0.0&package=pypi%2Fgetscope%401.0.0

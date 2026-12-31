# Suspicious package report: `@dylanpiercey/work` 0.2.116 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@dylanpiercey/work` |
| Version | `0.2.116` |
| Ecosystem | npm |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-29T16:40:46Z |
| Scanned | 2026-12-31T03:08:39Z |
| Registry page | https://www.npmjs.com/package/@dylanpiercey/work/v/0.2.116 |

## Indicators

- **npm-install-hook** (high, +40): 'postinstall' script runs a shell, downloader or inline code at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "chmod +x node_modules/node-pty/prebuilds/*/spawn-helper node_modules/node-pty/build/Release/spawn-helper 2>/dev/null || true"
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/install.sh`:

  ```text
  # curl -fsSL https://cdn.jsdelivr.net/npm/@dylanpiercey/work/install.sh | bash
  ```


## Suggested text for an upstream report

The npm package `@dylanpiercey/work` version `0.2.116` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- 'postinstall' script runs a shell, downloader or inline code at install time.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40dylanpiercey%2Fwork%400.2.116&package=npm%2F%40dylanpiercey%2Fwork%400.2.116

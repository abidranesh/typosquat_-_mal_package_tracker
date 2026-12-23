# Suspicious package report: `@kaitranntt/ccs` 8.11.1-dev.20 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@kaitranntt/ccs` |
| Version | `8.11.1-dev.20` |
| Ecosystem | npm |
| Risk score | 89 / 100 (high) |
| Published | 2026-12-22T18:04:37Z |
| Scanned | 2026-12-23T23:52:25Z |
| Registry page | https://www.npmjs.com/package/@kaitranntt/ccs/v/8.11.1-dev.20 |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/utils/websearch/opencode-cli.d.ts`:

  ```text
  * Install: curl -fsSL https://opencode.ai/install | bash
  ```

- **npm-install-hook** (medium, +25): 'preinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "preinstall": "node scripts/preinstall.js"
  ```

- **npm-install-hook** (medium, +25): 'postinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node scripts/postinstall.js"
  ```

- **sparse-metadata** (info, +4): Missing or placeholder README.

## Suggested text for an upstream report

The npm package `@kaitranntt/ccs` version `8.11.1-dev.20` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- 'preinstall' script runs a bundled JavaScript file at install time.
- 'postinstall' script runs a bundled JavaScript file at install time.
- Missing or placeholder README.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40kaitranntt%2Fccs%408.11.1-dev.20&package=npm%2F%40kaitranntt%2Fccs%408.11.1-dev.20

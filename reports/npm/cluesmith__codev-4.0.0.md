# Suspicious package report: `@cluesmith/codev` 4.0.0 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@cluesmith/codev` |
| Version | `4.0.0` |
| Ecosystem | npm |
| Risk score | 89 / 100 (high) |
| Published | 2026-12-08T18:49:40Z |
| Scanned | 2026-12-10T03:45:59Z |
| Registry page | https://www.npmjs.com/package/@cluesmith/codev/v/4.0.0 |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/lib/claude-cli.js`:

  ```text
  export const CLAUDE_INSTALL_HINT = 'Install claude: `curl -fsSL https://claude.ai/install.sh | bash` for the native install, or ' +
  ```

- **npm-install-hook** (medium, +25): 'preinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "preinstall": "node ./scripts/preinstall.mjs"
  ```

- **npm-install-hook** (medium, +25): 'postinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node ./scripts/postinstall.mjs"
  ```

- **sparse-metadata** (info, +4): Missing or placeholder README.

## Suggested text for an upstream report

The npm package `@cluesmith/codev` version `4.0.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- 'preinstall' script runs a bundled JavaScript file at install time.
- 'postinstall' script runs a bundled JavaScript file at install time.
- Missing or placeholder README.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40cluesmith%2Fcodev%404.0.0&package=npm%2F%40cluesmith%2Fcodev%404.0.0

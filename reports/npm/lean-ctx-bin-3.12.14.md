# Suspicious package report: `lean-ctx-bin` 3.12.14 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `lean-ctx-bin` |
| Version | `3.12.14` |
| Ecosystem | npm |
| Risk score | 85 / 100 (high) |
| Published | 2026-12-06T18:17:48Z |
| Scanned | 2026-12-08T03:06:47Z |
| Registry page | https://www.npmjs.com/package/lean-ctx-bin/v/3.12.14 |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/postinstall.js`:

  ```text
  console.error(" 2. curl -fsSL https://leanctx.com/install.sh | sh");
  ```

- **npm-install-hook** (medium, +25): 'preinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "preinstall": "node preinstall.js"
  ```

- **npm-install-hook** (medium, +25): 'postinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node postinstall.js"
  ```


## Suggested text for an upstream report

The npm package `lean-ctx-bin` version `3.12.14` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- 'preinstall' script runs a bundled JavaScript file at install time.
- 'postinstall' script runs a bundled JavaScript file at install time.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Flean-ctx-bin%403.12.14&package=npm%2Flean-ctx-bin%403.12.14

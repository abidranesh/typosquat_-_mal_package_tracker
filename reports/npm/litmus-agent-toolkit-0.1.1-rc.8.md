# Suspicious package report: `litmus-agent-toolkit` 0.1.1-rc.8 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `litmus-agent-toolkit` |
| Version | `0.1.1-rc.8` |
| Ecosystem | npm |
| Risk score | 88 / 100 (high) |
| Published | 2026-12-04T02:59:24Z |
| Scanned | 2026-12-05T16:37:36Z |
| Registry page | https://www.npmjs.com/package/litmus-agent-toolkit/v/0.1.1-rc.8 |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/install.sh`:

  ```text
  # curl -fsSL https://toolkit.litmus.dev/install.sh | sh
  ```

- **npm-install-hook** (medium, +25): 'postinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node install.cjs"
  ```

- **binary-dropper** (medium, +20): Compiled executable or library in a package that is not declared as native.

  Evidence in `package/bin/litmus.exe`:

  ```text
  package/bin/litmus.exe (binary by extension)
  ```

- **sparse-metadata** (info, +8): Missing or placeholder README, repository URL.

## Suggested text for an upstream report

The npm package `litmus-agent-toolkit` version `0.1.1-rc.8` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- 'postinstall' script runs a bundled JavaScript file at install time.
- Compiled executable or library in a package that is not declared as native.
- Missing or placeholder README, repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Flitmus-agent-toolkit%400.1.1-rc.8&package=npm%2Flitmus-agent-toolkit%400.1.1-rc.8

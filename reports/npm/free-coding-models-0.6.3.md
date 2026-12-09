# Suspicious package report: `free-coding-models` 0.6.3 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `free-coding-models` |
| Version | `0.6.3` |
| Ecosystem | npm |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-07T17:57:48Z |
| Scanned | 2026-12-09T00:55:30Z |
| Registry page | https://www.npmjs.com/package/free-coding-models/v/0.6.3 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/src/core/router-daemon.js`:

  ```text
  // 📖 Without this, `pathname` like `/../../etc/passwd` escapes the dist root.
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/src/core/tool-bootstrap.js`:

  ```text
  shellCommand: 'curl -fsSL https://github.com/block/goose/releases/download/stable/download_cli.sh | CONFIGURE=false bash',
  ```


## Suggested text for an upstream report

The npm package `free-coding-models` version `0.6.3` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Ffree-coding-models%400.6.3&package=npm%2Ffree-coding-models%400.6.3

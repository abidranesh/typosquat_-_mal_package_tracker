# Suspicious package report: `seesby` 0.11.0 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `seesby` |
| Version | `0.11.0` |
| Ecosystem | npm |
| Risk score | 100 / 100 (high) |
| Published | 2026-12-26T06:51:18Z |
| Scanned | 2026-12-28T02:48:26Z |
| Registry page | https://www.npmjs.com/package/seesby/v/0.11.0 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/src/guard-actions.js`:

  ```text
  // Code given on the command line: python -c "open('/home/me/.ssh/id_rsa')".
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/src/text.js`:

  ```text
  /(curl|wget|iwr|irm|Invoke-WebRequest|Invoke-RestMethod)\b((?!(curl|wget|iwr|irm|Invoke-WebRequest|Invoke-RestMethod)\b)[^|;&])*\|\s*((sudo|env)\s+)?(\/\S*\/)?((ba|z|da)?sh|iex|Invoke-Expression)\b/,…
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `package/src/guard-danger.js`:

  ```text
  // All variables, sent on: env | curl ...
  ```


## Suggested text for an upstream report

The npm package `seesby` version `0.11.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Code serialises the whole process environment in a file that makes network calls.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fseesby%400.11.0&package=npm%2Fseesby%400.11.0

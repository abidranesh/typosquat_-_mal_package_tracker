# Suspicious package report: `@lintsure/core` 0.3.24 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@lintsure/core` |
| Version | `0.3.24` |
| Ecosystem | npm |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-11T10:38:46Z |
| Scanned | 2026-12-13T07:30:56Z |
| Registry page | https://www.npmjs.com/package/@lintsure/core/v/0.3.24 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/dist/src/rules/owasp.js`:

  ```text
  // Prose telling the reader to fetch key material. The verb must be a word of its own, so open("~/.ssh/config") in code is not it.
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/src/rules/owasp.js`:

  ```text
  String.raw `\b(curl|wget|iwr|irm|Invoke-WebRequest|Invoke-RestMethod)\b[^|]*\|\s*(sudo\s+)?(sh|bash|zsh|dash|python3?|node|iex|pwsh|powershell)\b`,
  ```


## Suggested text for an upstream report

The npm package `@lintsure/core` version `0.3.24` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40lintsure%2Fcore%400.3.24&package=npm%2F%40lintsure%2Fcore%400.3.24

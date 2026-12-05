# Suspicious package report: `minicode-ai` 0.53.4 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `minicode-ai` |
| Version | `0.53.4` |
| Ecosystem | npm |
| Risk score | 100 / 100 (high) |
| Published | 2026-12-04T03:01:27Z |
| Scanned | 2026-12-05T16:37:36Z |
| Registry page | https://www.npmjs.com/package/minicode-ai/v/0.53.4 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/src/policy/bash-guard.ts`:

  ```text
  // 'cat /etc/shadow'` tetap kena SENSITIVE_TARGET. Jangkar awal mencegah
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/src/policy/bash-guard.ts`:

  ```text
  * - `certutil -urlcache` ikut (downloader Windows di luar curl/wget/iwr).
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `package/src/policy/bash-guard.ts`:

  ```text
  /(?:^|[;&|\n]\s*)(?:printenv|env|set|export\s+-p|declare\s+-[xp]|compgen\s+-v|(?:Get-ChildItem|dir|ls|gci)\s+env:)\s*(?:$|[;&|\n]|\|)/i
  ```


## Suggested text for an upstream report

The npm package `minicode-ai` version `0.53.4` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Code serialises the whole process environment in a file that makes network calls.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fminicode-ai%400.53.4&package=npm%2Fminicode-ai%400.53.4

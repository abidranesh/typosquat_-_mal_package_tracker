# Suspicious package report: `chatccc` 0.2.337 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `chatccc` |
| Version | `0.2.337` |
| Ecosystem | npm |
| Risk score | 73 / 100 (high) |
| Published | 2026-12-27T09:50:52Z |
| Scanned | 2026-12-28T21:38:50Z |
| Registry page | https://www.npmjs.com/package/chatccc/v/0.2.337 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/dist/src/cursor-usage.js`:

  ```text
  const localStatePath = join(process.env.APPDATA || "", "Cursor", "Local State");
  ```

- **npm-install-hook** (medium, +25): 'postinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node scripts/postinstall-sharp-check.mjs"
  ```

- **sparse-metadata** (info, +8): Missing or placeholder README, repository URL.

## Suggested text for an upstream report

The npm package `chatccc` version `0.2.337` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- 'postinstall' script runs a bundled JavaScript file at install time.
- Missing or placeholder README, repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fchatccc%400.2.337&package=npm%2Fchatccc%400.2.337

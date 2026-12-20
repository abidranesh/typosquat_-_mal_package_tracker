# Suspicious package report: `getalfred` 0.11.3 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `getalfred` |
| Version | `0.11.3` |
| Ecosystem | npm |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-18T06:33:24Z |
| Scanned | 2026-12-20T01:51:21Z |
| Registry page | https://www.npmjs.com/package/getalfred/v/0.11.3 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/src/lib/agent-chrome.ts`:

  ```text
  * Chrome's own "Local State" (what Chrome's profile menu shows); a profile it doesn't name is shown by its folder.
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/src/bridge.ts`:

  ```text
  if (!r.ok) { await say(`I couldn't open Terminal on your Mac (${r.error ?? 'no reason given'}). In Terminal, paste: curl -fsSL https://raw.githubusercontent.com/udayanwalvekar/vault/main/install.sh |…
  ```


## Suggested text for an upstream report

The npm package `getalfred` version `0.11.3` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fgetalfred%400.11.3&package=npm%2Fgetalfred%400.11.3

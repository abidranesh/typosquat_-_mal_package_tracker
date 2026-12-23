# Suspicious package report: `@vasperastudio/vaspera` 2.29.1 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@vasperastudio/vaspera` |
| Version | `2.29.1` |
| Ecosystem | npm |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-21T16:54:59Z |
| Scanned | 2026-12-22T23:55:17Z |
| Registry page | https://www.npmjs.com/package/@vasperastudio/vaspera/v/2.29.1 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/dist/agents/adversary/tactics/injection.js`:

  ```text
  payload: "; cat /etc/passwd",
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/scanners/grype.js`:

  ```text
  "curl -sSfL https://raw.githubusercontent.com/anchore/grype/main/install.sh | sh -s -- -b /usr/local/bin",
  ```


## Suggested text for an upstream report

The npm package `@vasperastudio/vaspera` version `2.29.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40vasperastudio%2Fvaspera%402.29.1&package=npm%2F%40vasperastudio%2Fvaspera%402.29.1

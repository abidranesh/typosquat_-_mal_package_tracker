# Suspicious package report: `@ulm0/gonogo` 0.34.2 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@ulm0/gonogo` |
| Version | `0.34.2` |
| Ecosystem | npm |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-31T01:38:12Z |
| Scanned | 2027-01-01T22:24:07Z |
| Registry page | https://www.npmjs.com/package/@ulm0/gonogo/v/0.34.2 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/dist/server/service.js`:

  ```text
  /** A user's home from /etc/passwd, else /home/<name>. */
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/shared/protocol.js`:

  ```text
  antigravity: { label: 'Antigravity CLI', bin: 'agy', hooks: false, mcp: false, modes: MODES.antigravity, modesBy: 'agy enforces this. A toolPermission saved in its own settings can change it.', paylo…
  ```


## Suggested text for an upstream report

The npm package `@ulm0/gonogo` version `0.34.2` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40ulm0%2Fgonogo%400.34.2&package=npm%2F%40ulm0%2Fgonogo%400.34.2

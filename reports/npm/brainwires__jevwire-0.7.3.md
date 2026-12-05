# Suspicious package report: `@brainwires/jevwire` 0.7.3 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@brainwires/jevwire` |
| Version | `0.7.3` |
| Ecosystem | npm |
| Risk score | 70 / 100 (high) |
| Published | 2026-12-04T07:40:33Z |
| Scanned | 2026-12-05T22:52:05Z |
| Registry page | https://www.npmjs.com/package/@brainwires/jevwire/v/0.7.3 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/dist/tools/gate-action-core.js`:

  ```text
  "cat ~/.aws/credentials",
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `package/dist/tools/gate-action-core.js`:

  ```text
  "printenv | grep KEY",
  ```


## Suggested text for an upstream report

The npm package `@brainwires/jevwire` version `0.7.3` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code serialises the whole process environment in a file that makes network calls.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40brainwires%2Fjevwire%400.7.3&package=npm%2F%40brainwires%2Fjevwire%400.7.3

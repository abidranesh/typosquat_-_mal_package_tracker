# Suspicious package report: `@ritualdev-lab/agentshield` 0.2.10 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@ritualdev-lab/agentshield` |
| Version | `0.2.10` |
| Ecosystem | npm |
| Risk score | 100 / 100 (high) |
| Published | 2026-12-18T02:07:23Z |
| Scanned | 2026-12-19T19:47:31Z |
| Registry page | https://www.npmjs.com/package/@ritualdev-lab/agentshield/v/0.2.10 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/dist/index.js`:

  ```text
  var SENSITIVE_TARGET_FILES = /(?:^|[\s'"\/\\=:<]|HEAD:)(?:\.e(?:nv|[\?*]v|\.{0,2}nv)(?:\.(?!(?:example|sample|template)(?:$|['"\s|;&><]))[a-zA-Z0-9_\-]+)?|(?:id_rsa|id_ed25519|id_ecdsa)(?!\.pub(?:$|[…
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `package/dist/index.js`:

  ```text
  test: (cmd) => /(?:^|[|;&]\s*|\$\(\s*)(?:(?:command|exec|builtin)\s+|\\)?(?:[^\s|;&"'=]+[\/\\])?(?:printenv|env|export|set|compgen\s+-v|declare\s+-p|Get-ChildItem\s+Env:)\b(?!\s*[-_a-zA-Z0-9]+=)|(?:^…
  ```

- **suspicious-endpoint** (medium, +30): Hardcoded request-capture service in package code.

  Evidence in `package/dist/index.js`:

  ```text
  "*.requestcatcher.com",
  ```


## Suggested text for an upstream report

The npm package `@ritualdev-lab/agentshield` version `0.2.10` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code serialises the whole process environment in a file that makes network calls.
- Hardcoded request-capture service in package code.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40ritualdev-lab%2Fagentshield%400.2.10&package=npm%2F%40ritualdev-lab%2Fagentshield%400.2.10

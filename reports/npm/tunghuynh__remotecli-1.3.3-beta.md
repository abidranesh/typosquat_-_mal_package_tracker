# Suspicious package report: `@tunghuynh/remotecli` 1.3.3-beta (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@tunghuynh/remotecli` |
| Version | `1.3.3-beta` |
| Ecosystem | npm |
| Risk score | 86 / 100 (high) |
| Published | 2026-12-01T05:01:04Z |
| Scanned | 2026-12-02T11:06:20Z |
| Registry page | https://www.npmjs.com/package/@tunghuynh/remotecli/v/1.3.3-beta |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 115 files)

  Evidence in `package/dist-server/shared/networkHosts.js`:

  ```text
  (function(_0x1c8ac6,_0x47cb18){var _0x5a1e31=_0x4510,_0x2befa5=_0x1c8ac6();while(!![]){try{var _0x34fae6=parseInt(_0x5a1e31(0x145))/0x1+-parseInt(_0x5a1e31(0x143))/0x2+parseInt(_0x5a1e31(0x144))/0x3*…
  ```

- **npm-install-hook** (medium, +25): 'postinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node scripts/fix-node-pty.js"
  ```

- **obfuscation** (low, +12): Long high-entropy string literal (entropy above 5.0 bits per character). (in 3 files)

  Evidence in `package/dist-server/server/modules/process-control/process-reader.js`:

  ```text
  jgXPC3qGpsbMB3jLywnOicGKCcbPBIbBu3LZDgvTlKrPywDUB3n0AwnZlLbYB2nLC3nDoJPhzxrqCM9JzxnZzxmOksKGEYb0CNKGEYbBChnJDxn0B21VyMPLy3rDqhSGCgLKid0GjhaUswq7ihbWAwqGpsbBAw50xsrWyxjLBNrZwYrWlKLKxtSGBMfTzsa9icrWlLb…
  ```

- **sparse-metadata** (info, +4): Missing or placeholder README.

## Suggested text for an upstream report

The npm package `@tunghuynh/remotecli` version `1.3.3-beta` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 115 files)
- 'postinstall' script runs a bundled JavaScript file at install time.
- Long high-entropy string literal (entropy above 5.0 bits per character). (in 3 files)
- Missing or placeholder README.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40tunghuynh%2Fremotecli%401.3.3-beta&package=npm%2F%40tunghuynh%2Fremotecli%401.3.3-beta

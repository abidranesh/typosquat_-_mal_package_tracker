# Suspicious package report: `@fajiang/fashuyun-cli` 1.11.0 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@fajiang/fashuyun-cli` |
| Version | `1.11.0` |
| Ecosystem | npm |
| Risk score | 74 / 100 (high) |
| Published | 2026-12-22T10:04:52Z |
| Scanned | 2026-12-23T13:37:15Z |
| Registry page | https://www.npmjs.com/package/@fajiang/fashuyun-cli/v/1.11.0 |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it.

  Evidence in `package/dist/index.js`:

  ```text
  'use strict';const _0x4b61c2=_0x4552;(function(_0x537cc3,_0x94f6b7){const _0x283718=_0x4552,_0x3b0ffe=_0x537cc3();while(!![]){try{const _0x55cdbb=-parseInt(_0x283718(0xde8))/0x1*(-parseInt(_0x283718(…
  ```

- **npm-install-hook** (medium, +25): 'postinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node ./scripts/postinstall.js"
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The npm package `@fajiang/fashuyun-cli` version `1.11.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it.
- 'postinstall' script runs a bundled JavaScript file at install time.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40fajiang%2Ffashuyun-cli%401.11.0&package=npm%2F%40fajiang%2Ffashuyun-cli%401.11.0

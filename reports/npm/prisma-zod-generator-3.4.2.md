# Suspicious package report: `prisma-zod-generator` 3.4.2 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `prisma-zod-generator` |
| Version | `3.4.2` |
| Ecosystem | npm |
| Risk score | 70 / 100 (high) |
| Published | 2026-12-29T13:51:42Z |
| Scanned | 2026-12-30T22:32:27Z |
| Registry page | https://www.npmjs.com/package/prisma-zod-generator/v/3.4.2 |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 27 files)

  Evidence in `package/lib/pro/index.js`:

  ```text
  'use strict';(function(_0x1aba56,_0x5d9d23){var _0xe1670b=_0x1aba56();function _0x1ea91e(_0xf7fb42,_0x48f6c4,_0x385a09,_0x1ffa79){return pzg_0x673f(_0xf7fb42- -0xa3,_0x385a09);}function _0xc40b9f(_0x…
  ```

- **npm-install-hook** (medium, +25): 'postinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node scripts/postinstall.js"
  ```


## Suggested text for an upstream report

The npm package `prisma-zod-generator` version `3.4.2` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 27 files)
- 'postinstall' script runs a bundled JavaScript file at install time.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fprisma-zod-generator%403.4.2&package=npm%2Fprisma-zod-generator%403.4.2

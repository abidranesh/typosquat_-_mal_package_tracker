# Suspicious package report: `dexbaileys` 1.15.1 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `dexbaileys` |
| Version | `1.15.1` |
| Ecosystem | npm |
| Risk score | 70 / 100 (high) |
| Published | 2026-12-25T15:31:06Z |
| Scanned | 2026-12-27T13:49:29Z |
| Registry page | https://www.npmjs.com/package/dexbaileys/v/1.15.1 |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it.

  Evidence in `package/lib/Utils/dex-credit.js`:

  ```text
  (function(_0x1f218f,_0x58c414){const _0x3b615c={_0x5f5b88:0x162,_0x38b70a:0x173,_0x32f0d4:0x387,_0x2cecb4:0x3a6,_0xe329e7:0x3d3,_0x127b00:0x377,_0x53e1ca:0x176,_0xce0208:0x157,_0x40147a:0x38e,_0xcc38…
  ```

- **npm-install-hook** (medium, +25): 'preinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "preinstall": "node ./engine-requirements.js"
  ```


## Suggested text for an upstream report

The npm package `dexbaileys` version `1.15.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it.
- 'preinstall' script runs a bundled JavaScript file at install time.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fdexbaileys%401.15.1&package=npm%2Fdexbaileys%401.15.1

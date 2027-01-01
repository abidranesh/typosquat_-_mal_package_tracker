# Suspicious package report: `c-terminal-liuyisong` 1.0.357 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `c-terminal-liuyisong` |
| Version | `1.0.357` |
| Ecosystem | npm |
| Risk score | 81 / 100 (high) |
| Published | 2026-12-31T02:11:18Z |
| Scanned | 2027-01-01T22:24:07Z |
| Registry page | https://www.npmjs.com/package/c-terminal-liuyisong/v/1.0.357 |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 2 files)

  Evidence in `package/dist/static/utils/key_crypto.js`:

  ```text
  function genCalcStr(_0x49984a,_0x25a8a2,_0x3d31ba,_0x24b4b9,_0x5e8649,_0x4d724d,_0x1c826c,_0x2bffaf,_0x66d11e,_0x4b23c1){if(!_0x49984a){return null;}const _0x393586=_0x49984a["\u006c\u0065\u006e\u006…
  ```

- **obfuscation** (medium, +20): Strings are assembled from long character-code chains.

  Evidence in `package/dist/static/utils/jdsdk.min.js`:

  ```text
  !function(e,t){"object"==typeof exports&&"undefined"!=typeof module?t(exports):"function"==typeof define&&define.amd?define(["exports"],t):t((e="undefined"!=typeof globalThis?globalThis:e||self).jmfe…
  ```

- **obfuscation** (low, +12): Long high-entropy string literal (entropy above 5.0 bits per character). (in 2 files)

  Evidence in `package/src/util/rsa.js`:

  ```text
  MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQCobhvSrXqU7fcVQP4Qq7bz2R4lF18VkuOgT5rVYWJZtZe3FpxUEZrWsR8QhQynUksS/cZHqZy7xujk9GnFB59mV1NgmSZbUA1zUJIyNwWCyhSUzxOnThWnwN7ffVulks0R9GTQwg2ApSdt+HK8n97L6hKSLiHiqhV…
  ```

- **sparse-metadata** (info, +4): Missing or placeholder README.

## Suggested text for an upstream report

The npm package `c-terminal-liuyisong` version `1.0.357` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 2 files)
- Strings are assembled from long character-code chains.
- Long high-entropy string literal (entropy above 5.0 bits per character). (in 2 files)
- Missing or placeholder README.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fc-terminal-liuyisong%401.0.357&package=npm%2Fc-terminal-liuyisong%401.0.357

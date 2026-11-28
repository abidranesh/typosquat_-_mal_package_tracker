# Suspicious package report: `southnote-sdk` 1.0.18 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `southnote-sdk` |
| Version | `1.0.18` |
| Ecosystem | npm |
| Risk score | 85 / 100 (high) |
| Published | 2026-11-27T02:27:47Z |
| Scanned | 2026-11-28T21:25:38Z |
| Registry page | https://www.npmjs.com/package/southnote-sdk/v/1.0.18 |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 51 files)

  Evidence in `package/app.js`:

  ```text
  function _0x50fd(_0x68470c,_0x314271){_0x68470c=_0x68470c-0x165;var _0x5ac001=_0x5ac0();var _0x50fd54=_0x5ac001[_0x68470c];if(_0x50fd['VwDGSg']===undefined){var _0x53eb29=function(_0x1bb08e){var _0x1…
  ```

- **obfuscation** (medium, +20): Strings are assembled from long character-code chains.

  Evidence in `package/towxml/parse/markdown/markdown.js`:

  ```text
  !function(e){if("object"==typeof exports&&"undefined"!=typeof module)module.exports=e();else if("function"==typeof define&&define.amd)define([],e);else{var r;r="undefined"!=typeof window?window:"unde…
  ```

- **obfuscation** (low, +12): Long high-entropy string literal (entropy above 5.0 bits per character). (in 2 files)

  Evidence in `package/assets/file/rules.js`:

  ```text
  77Yi5lIa77Yj5zcR5PYj5Rov5B6l44cb6kgm5Ps/5Rov6kEe56Ab5Q2I55Qe5yw25lUw5yAf5A6555Qe77YBcU+8Ios6Jo+8IEIxKoINHUIIQ+wfRoIUPoEAHowBVEMzHEAZLEoaGEwBVEMzHEwfRoE6PU+8Jos7PEwpIUs6UUEXU+AzRUMaGUs7T+waVoEAHo+8MWR…
  ```

- **sparse-metadata** (info, +8): Missing or placeholder README, repository URL.

## Suggested text for an upstream report

The npm package `southnote-sdk` version `1.0.18` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 51 files)
- Strings are assembled from long character-code chains.
- Long high-entropy string literal (entropy above 5.0 bits per character). (in 2 files)
- Missing or placeholder README, repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fsouthnote-sdk%401.0.18&package=npm%2Fsouthnote-sdk%401.0.18

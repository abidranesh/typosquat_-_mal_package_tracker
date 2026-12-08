# Suspicious package report: `react-native-consumet` 5.3.0 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `react-native-consumet` |
| Version | `5.3.0` |
| Ecosystem | npm |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-07T09:10:52Z |
| Scanned | 2026-12-08T14:24:49Z |
| Registry page | https://www.npmjs.com/package/react-native-consumet/v/5.3.0 |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 5 files)

  Evidence in `package/src/extractors/packer.ts`:

  ```text
  // One eval(function(p,a,c,k,e,d){...}('payload',radix,count,'words'.split('|'))) block. The payload
  ```

- **suspicious-endpoint** (medium, +30): Hardcoded paste or file-drop host in package code.

  Evidence in `package/lib/commonjs/extractors/file-hosts.js`:

  ```text
  /** Whether `url` is a Gofile page (`gofile.io/d/<id>`) rather than a file on it; the Gofile extractor finds the file. */
  ```


## Suggested text for an upstream report

The npm package `react-native-consumet` version `5.3.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 5 files)
- Hardcoded paste or file-drop host in package code.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Freact-native-consumet%405.3.0&package=npm%2Freact-native-consumet%405.3.0

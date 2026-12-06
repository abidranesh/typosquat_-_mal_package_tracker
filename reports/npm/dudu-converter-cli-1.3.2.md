# Suspicious package report: `dudu-converter-cli` 1.3.2 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `dudu-converter-cli` |
| Version | `1.3.2` |
| Ecosystem | npm |
| Risk score | 84 / 100 (high) |
| Published | 2026-12-04T09:30:56Z |
| Scanned | 2026-12-06T03:53:36Z |
| Registry page | https://www.npmjs.com/package/dudu-converter-cli/v/1.3.2 |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it.

  Evidence in `package/release/cli.js`:

  ```text
  function _0x4956(_0x39892a,_0x40edc2){_0x39892a=_0x39892a-(0x38*-0x22+0xe7+-0x3*-0x27a);var _0x1a8233=_0x38e0();var _0x585088=_0x1a8233[_0x39892a];return _0x585088;}var _0x4793a0=_0x4956,_0x134f07=_0…
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/web/dist/install.sh`:

  ```text
  # 用法：curl -fsSL https://duduer.com/install.sh | sh
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The npm package `dudu-converter-cli` version `1.3.2` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it.
- Code downloads a file and then executes it or marks it executable.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fdudu-converter-cli%401.3.2&package=npm%2Fdudu-converter-cli%401.3.2

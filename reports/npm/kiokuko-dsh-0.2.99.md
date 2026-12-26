# Suspicious package report: `kiokuko-dsh` 0.2.99 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `kiokuko-dsh` |
| Version | `0.2.99` |
| Ecosystem | npm |
| Risk score | 80 / 100 (high) |
| Published | 2026-12-24T23:52:18Z |
| Scanned | 2026-12-26T20:30:22Z |
| Registry page | https://www.npmjs.com/package/kiokuko-dsh/v/0.2.99 |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/scripts/install-phpantom.mjs`:

  ```text
  const response = await fetch(url, { signal: AbortSignal.timeout(60_000) })
  ```

- **npm-install-hook** (medium, +25): 'postinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node scripts/install-phpantom.mjs --optional && node scripts/install-lisp.mjs --optional"
  ```

- **binary-dropper** (medium, +20): Compiled executable or library in a package that is not declared as native.

  Evidence in `package/guardrail/aarch64-apple-darwin/kiokuko-guardrail`:

  ```text
  package/guardrail/aarch64-apple-darwin/kiokuko-guardrail (Mach-O), package/guardrail/aarch64-unknown-linux-musl/kiokuko-guardrail (ELF), package/guardrail/x86_64-unknown-linux-musl/kiokuko-guardrail …
  ```


## Suggested text for an upstream report

The npm package `kiokuko-dsh` version `0.2.99` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- 'postinstall' script runs a bundled JavaScript file at install time.
- Compiled executable or library in a package that is not declared as native.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fkiokuko-dsh%400.2.99&package=npm%2Fkiokuko-dsh%400.2.99

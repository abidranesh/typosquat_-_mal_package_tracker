# Suspicious package report: `avpull` 0.10.0 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `avpull` |
| Version | `0.10.0` |
| Ecosystem | npm |
| Risk score | 80 / 100 (high) |
| Published | 2026-12-25T15:25:23Z |
| Scanned | 2026-12-27T13:49:29Z |
| Registry page | https://www.npmjs.com/package/avpull/v/0.10.0 |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/scripts/copy-ffmpeg.js`:

  ```text
  const res = await fetch(url, { redirect: 'follow' });
  ```

- **npm-install-hook** (medium, +25): 'postinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node scripts/postinstall.js"
  ```

- **binary-dropper** (medium, +20): Compiled executable or library in a package that is not declared as native.

  Evidence in `package/bin/innertube`:

  ```text
  package/bin/innertube (ELF)
  ```


## Suggested text for an upstream report

The npm package `avpull` version `0.10.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- 'postinstall' script runs a bundled JavaScript file at install time.
- Compiled executable or library in a package that is not declared as native.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Favpull%400.10.0&package=npm%2Favpull%400.10.0

# Suspicious package report: `bun-rad-studio` 1.6.19 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `bun-rad-studio` |
| Version | `1.6.19` |
| Ecosystem | npm |
| Risk score | 100 / 100 (high) |
| Published | 2026-12-28T01:51:53Z |
| Scanned | 2026-12-29T12:23:46Z |
| Registry page | https://www.npmjs.com/package/bun-rad-studio/v/1.6.19 |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/bin/_runner.mjs`:

  ```text
  console.error(" Install Bun via: npm install -g bun OR curl -fsSL https://bun.sh/install | bash");
  ```

- **npm-install-hook** (medium, +25): 'postinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node ./scripts/postinstall.mjs"
  ```

- **suspicious-endpoint** (medium, +20): URL with a raw IP address instead of a hostname.

  Evidence in `package/cli/speedtest-cli.js`:

  ```text
  import"../_chunks/index-z7xgqeey.js";import"../_chunks/index-m49ztvh2.js";import{o,p}from"../_chunks/index-9s8wryms.js";var e=p.newApp("speedtest_cli","1.0.0").setDescription("Fast network latency an…
  ```

- **binary-dropper** (medium, +20): Compiled executable or library in a package that is not declared as native.

  Evidence in `package/lib/libwebview-arm64.so`:

  ```text
  package/lib/libwebview-arm64.so (ELF), package/lib/libwebview-x64.so (ELF), package/lib/libwebview.dll (Windows PE) and 1 more
  ```


## Suggested text for an upstream report

The npm package `bun-rad-studio` version `1.6.19` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- 'postinstall' script runs a bundled JavaScript file at install time.
- URL with a raw IP address instead of a hostname.
- Compiled executable or library in a package that is not declared as native.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fbun-rad-studio%401.6.19&package=npm%2Fbun-rad-studio%401.6.19

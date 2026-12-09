# Suspicious package report: `create-byan-agent` 2.61.4 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `create-byan-agent` |
| Version | `2.61.4` |
| Ecosystem | npm |
| Risk score | 70 / 100 (high) |
| Published | 2026-12-07T17:43:07Z |
| Scanned | 2026-12-09T00:55:30Z |
| Registry page | https://www.npmjs.com/package/create-byan-agent/v/2.61.4 |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it.

  Evidence in `package/install/lib/codex-hooks-setup.js`:

  ```text
  return [5,6].includes(parts.length)&&parts[0]==='node'&&parts[1]==='-e'&&parts[2].startsWith("'/*BYAN_NATIVE_INTEGRITY_V1*/eval(Buffer.from(")&&parts[2].endsWith(".toString())'")&&Buffer.from(parts[3…
  ```

- **npm-install-hook** (medium, +25): 'postinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node install/lib/security/patch-deepmerge.cjs"
  ```


## Suggested text for an upstream report

The npm package `create-byan-agent` version `2.61.4` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it.
- 'postinstall' script runs a bundled JavaScript file at install time.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fcreate-byan-agent%402.61.4&package=npm%2Fcreate-byan-agent%402.61.4

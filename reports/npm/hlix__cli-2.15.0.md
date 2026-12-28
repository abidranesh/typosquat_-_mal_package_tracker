# Suspicious package report: `@hlix/cli` 2.15.0 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@hlix/cli` |
| Version | `2.15.0` |
| Ecosystem | npm |
| Risk score | 100 / 100 (high) |
| Published | 2026-12-27T09:36:34Z |
| Scanned | 2026-12-28T21:38:50Z |
| Registry page | https://www.npmjs.com/package/@hlix/cli/v/2.15.0 |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it.

  Evidence in `package/dist/index-2a3bsyyr.js`:

  ```text
  `;function G(e=".",t="index.html"){return`python3 -c 'import base64,sys;exec(base64.b64decode(sys.argv[1]))' ${L(me)} "$PREVIEW_PUBLIC_PATH" ${e}${t==="index.html"?"":` ${oe(t)}`}`}function se(e){if(…
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/index-hkgekz73.js`:

  ```text
  import{z}from"./index-vdgksaen.js";import{s}from"./index-73zarpjj.js";import{c,u}from"./index-bt4fsqkw.js";import{existsSync as p,linkSync as T,readdirSync as E,readFileSync as w,renameSync as j,rmSy…
  ```

- **npm-install-hook** (medium, +25): 'postinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node install.cjs"
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The npm package `@hlix/cli` version `2.15.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it.
- Code downloads a file and then executes it or marks it executable.
- 'postinstall' script runs a bundled JavaScript file at install time.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40hlix%2Fcli%402.15.0&package=npm%2F%40hlix%2Fcli%402.15.0

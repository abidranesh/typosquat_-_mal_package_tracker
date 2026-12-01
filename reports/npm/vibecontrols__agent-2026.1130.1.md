# Suspicious package report: `@vibecontrols/agent` 2026.1130.1 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@vibecontrols/agent` |
| Version | `2026.1130.1` |
| Ecosystem | npm |
| Risk score | 95 / 100 (high) |
| Published | 2026-11-30T04:16:37Z |
| Scanned | 2026-12-01T12:22:56Z |
| Registry page | https://www.npmjs.com/package/@vibecontrols/agent/v/2026.1130.1 |

## Indicators

- **npm-install-hook** (high, +40): 'postinstall' script runs a shell, downloader or inline code at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node -e "try{require('node:fs').accessSync('./dist/postinstall-shim-fix.cjs');require('node:child_process').execFileSync(process.execPath,['./dist/postinstall-shim-fix.cjs'],{stdio:'i…
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/index-85jn7v8t.js`:

  ```text
  }`,Mn="VIBE_BOOTSTRAP_JSON=";function Vo(t){for(let s of t.split(/\r?\n/)){let i=s.indexOf(Mn);if(i>=0)try{return JSON.parse(s.slice(i+Mn.length))}catch{}}let n=t.indexOf("{"),o=t.lastIndexOf("}");if…
  ```

- **obfuscation** (medium, +20): Strings are assembled from long character-code chains.

  Evidence in `package/dist/index-01fp85ft.js`:

  ```text
  import{EventEmitter as ql}from"events";import{Buffer as s2}from"buffer";import{Buffer as ws}from"buffer";import{EventEmitter as G2}from"events";import{mkdir as K2,writeFile as W2}from"fs/promises";im…
  ```


## Suggested text for an upstream report

The npm package `@vibecontrols/agent` version `2026.1130.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- 'postinstall' script runs a shell, downloader or inline code at install time.
- Code downloads a file and then executes it or marks it executable.
- Strings are assembled from long character-code chains.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40vibecontrols%2Fagent%402026.1130.1&package=npm%2F%40vibecontrols%2Fagent%402026.1130.1

# Suspicious package report: `bostrat-node` 1.21.0 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `bostrat-node` |
| Version | `1.21.0` |
| Ecosystem | npm |
| Risk score | 100 / 100 (high) |
| Published | 2026-12-24T04:37:22Z |
| Scanned | 2026-12-25T19:28:55Z |
| Registry page | https://www.npmjs.com/package/bostrat-node/v/1.21.0 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/dist/cli.js`:

  ```text
  `).filter(t=>t&&!t.startsWith("#")).map(t=>t.split(":"))}catch{return[]}}function bd(e,t=process.env){let r=yd(t.BOSTRAT_PASSWD_FILE||"/etc/passwd").find(o=>o[0]===String(e)||o[2]===String(e));return…
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/cli.js`:

  ```text
  `});import{execFile as Hk}from"node:child_process";import{promisify as Wk}from"node:util";import rh from"node:fs";import qk from"node:os";function sh(e){return`/tmp/tmux-${e}/default`}function Kk({ex…
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `package/dist/index.js`:

  ```text
  var ose=Object.defineProperty;var z=(e,t,n)=>()=>{if(n)throw n[0];try{return e&&(t=e(e=0)),t}catch(r){throw n=[r],r}};var vo=(e,t)=>{for(var n in t)ose(e,n,{get:t[n],enumerable:!0})};import Ao from"n…
  ```

- **npm-install-hook** (medium, +25): 'postinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node fix-pty.js"
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The npm package `bostrat-node` version `1.21.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Code serialises the whole process environment in a file that makes network calls.
- 'postinstall' script runs a bundled JavaScript file at install time.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fbostrat-node%401.21.0&package=npm%2Fbostrat-node%401.21.0

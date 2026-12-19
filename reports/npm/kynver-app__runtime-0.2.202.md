# Suspicious package report: `@kynver-app/runtime` 0.2.202 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@kynver-app/runtime` |
| Version | `0.2.202` |
| Ecosystem | npm |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-17T20:54:41Z |
| Scanned | 2026-12-19T11:04:59Z |
| Registry page | https://www.npmjs.com/package/@kynver-app/runtime/v/0.2.202 |

## Indicators

- **npm-install-hook** (high, +40): 'postinstall' script runs a shell, downloader or inline code at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node -e "import('./scripts/postinstall-banner.mjs').catch(()=>{})""
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/cli.js`:

  ```text
  `)}function oT(e,t,r,n={}){let o=Jr();if(ba().write(e,r)){let i={...o,...n};delete i[t],i.store="keychain",i.keychainAccounts=Array.from(new Set([...o.keychainAccounts??[],e])).sort(),zc(i);return}zc…
  ```


## Suggested text for an upstream report

The npm package `@kynver-app/runtime` version `0.2.202` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- 'postinstall' script runs a shell, downloader or inline code at install time.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40kynver-app%2Fruntime%400.2.202&package=npm%2F%40kynver-app%2Fruntime%400.2.202

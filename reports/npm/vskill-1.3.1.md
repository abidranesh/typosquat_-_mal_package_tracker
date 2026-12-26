# Suspicious package report: `vskill` 1.3.1 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `vskill` |
| Version | `1.3.1` |
| Ecosystem | npm |
| Risk score | 71 / 100 (high) |
| Published | 2026-12-24T23:56:37Z |
| Scanned | 2026-12-26T20:30:22Z |
| Registry page | https://www.npmjs.com/package/vskill/v/1.3.1 |
| Possibly imitating | `skills` |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/scanner/installer-hosts.d.ts`:

  ```text
  * `curl -fsSL https://bun.sh/install | bash` or
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `package/dist/scanner/inert.js`:

  ```text
  const EXEC_NAME = /^(?:node|nodejs|python[0-9.]*|py|bash|sh|zsh|dash|ksh|fish|deno|bun|bunx|npx|pnpx|uvx|tsx|ts-node|ruby|perl|php|lua|pwsh|powershell|osascript|cscript|wscript|eval|iex|invoke-expres…
  ```

- **typosquat** (low, +6): Name is 2 edit(s) from popular package 'skills' (two edits apart).

## Suggested text for an upstream report

The npm package `vskill` version `1.3.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- Code serialises the whole process environment in a file that makes network calls.
- Name is 2 edit(s) from popular package 'skills' (two edits apart).

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fvskill%401.3.1&package=npm%2Fvskill%401.3.1

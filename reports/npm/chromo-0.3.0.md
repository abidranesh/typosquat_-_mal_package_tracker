# Suspicious package report: `chromo` 0.3.0 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `chromo` |
| Version | `0.3.0` |
| Ecosystem | npm |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-24T04:50:41Z |
| Scanned | 2026-12-25T19:28:55Z |
| Registry page | https://www.npmjs.com/package/chromo/v/0.3.0 |
| Possibly imitating | `khroma` |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/agents/claude.js`:

  ```text
  install: { mac: ["/bin/sh", "-c", "curl -fsSL https://claude.ai/install.sh | bash"], linux: ["/bin/sh", "-c", "curl -fsSL https://claude.ai/install.sh | bash"], docs: "https://code.claude.com/docs/en…
  ```

- **new-publisher-similar-name** (medium, +20): Recently created package from a publisher with little history, with a name similar to popular package 'khroma'.
- **typosquat** (low, +12): Name is 2 edit(s) from popular package 'khroma' (two edits apart).
- **sparse-metadata** (info, +8): Missing or placeholder README, repository URL.

## Suggested text for an upstream report

The npm package `chromo` version `0.3.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- Recently created package from a publisher with little history, with a name similar to popular package 'khroma'.
- Name is 2 edit(s) from popular package 'khroma' (two edits apart).
- Missing or placeholder README, repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fchromo%400.3.0&package=npm%2Fchromo%400.3.0

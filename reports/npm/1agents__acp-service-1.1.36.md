# Suspicious package report: `@1agents/acp-service` 1.1.36 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@1agents/acp-service` |
| Version | `1.1.36` |
| Ecosystem | npm |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-25T15:27:45Z |
| Scanned | 2026-12-27T13:49:29Z |
| Registry page | https://www.npmjs.com/package/@1agents/acp-service/v/1.1.36 |

## Indicators

- **npm-install-hook** (high, +40): 'postinstall' script runs a shell, downloader or inline code at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node -e "try{require('node:fs').accessSync('vendor/dsh/sync-global.js')}catch{process.exit(0)}require('node:child_process').execFileSync(process.execPath,['vendor/dsh/sync-global.js']…
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/src/catalog-descriptors.js`:

  ```text
  "install_command": "curl -fsSL https://x.ai/cli/install.sh | bash"
  ```


## Suggested text for an upstream report

The npm package `@1agents/acp-service` version `1.1.36` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- 'postinstall' script runs a shell, downloader or inline code at install time.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%401agents%2Facp-service%401.1.36&package=npm%2F%401agents%2Facp-service%401.1.36

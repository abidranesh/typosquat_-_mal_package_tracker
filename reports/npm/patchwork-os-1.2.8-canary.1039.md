# Suspicious package report: `patchwork-os` 1.2.8-canary.1039 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `patchwork-os` |
| Version | `1.2.8-canary.1039` |
| Ecosystem | npm |
| Risk score | 94 / 100 (high) |
| Published | 2026-12-07T09:37:41Z |
| Scanned | 2026-12-08T14:24:49Z |
| Registry page | https://www.npmjs.com/package/patchwork-os/v/1.2.8-canary.1039 |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/companions/registry.js`:

  ```text
  " curl -fsSL https://raw.githubusercontent.com/DeusData/codebase-memory-mcp/main/install.sh | bash\n" +
  ```

- **suspicious-endpoint** (medium, +30): Hardcoded ngrok tunnel in package code.

  Evidence in `package/dist/config.js`:

  ```text
  --issuer-url <url> Public URL for OAuth 2.0 (e.g. https://abc.ngrok-free.app)
  ```

- **npm-install-hook** (medium, +25): 'postinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node scripts/postinstall.mjs || true"
  ```

- **sparse-metadata** (info, +4): Missing or placeholder README.

## Suggested text for an upstream report

The npm package `patchwork-os` version `1.2.8-canary.1039` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- Hardcoded ngrok tunnel in package code.
- 'postinstall' script runs a bundled JavaScript file at install time.
- Missing or placeholder README.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fpatchwork-os%401.2.8-canary.1039&package=npm%2Fpatchwork-os%401.2.8-canary.1039

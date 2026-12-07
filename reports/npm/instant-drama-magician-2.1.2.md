# Suspicious package report: `instant-drama-magician` 2.1.2 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `instant-drama-magician` |
| Version | `2.1.2` |
| Ecosystem | npm |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-05T16:42:20Z |
| Scanned | 2026-12-07T13:07:50Z |
| Registry page | https://www.npmjs.com/package/instant-drama-magician/v/2.1.2 |

## Indicators

- **npm-install-hook** (high, +40): 'postinstall' script runs a shell, downloader or inline code at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "prisma generate && node -e "if(require('fs').existsSync('scripts/setup-mac-dev-app.mjs'))import('./scripts/setup-mac-dev-app.mjs')""
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/src/presentation/components/GrokGatewaySetupCard.tsx`:

  ```text
  'curl -fsSL https://x.ai/cli/install.sh | bash'
  ```


## Suggested text for an upstream report

The npm package `instant-drama-magician` version `2.1.2` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- 'postinstall' script runs a shell, downloader or inline code at install time.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Finstant-drama-magician%402.1.2&package=npm%2Finstant-drama-magician%402.1.2

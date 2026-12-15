# Suspicious package report: `@supatype/cli` 0.19.0 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@supatype/cli` |
| Version | `0.19.0` |
| Ecosystem | npm |
| Risk score | 83 / 100 (high) |
| Published | 2026-12-14T02:14:35Z |
| Scanned | 2026-12-15T08:34:38Z |
| Registry page | https://www.npmjs.com/package/@supatype/cli/v/0.19.0 |

## Indicators

- **npm-install-hook** (high, +40): 'postinstall' script runs a shell, downloader or inline code at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node --input-type=module --eval "import{existsSync}from'node:fs';import{resolve}from'node:path';import{pathToFileURL}from'node:url';const f=resolve(process.cwd(),'dist/scripts/postins…
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/cli-release-check.js`:

  ```text
  return ["supatype self-update", "or re-run the installer: curl -fsSL https://supatype.com/install.sh | bash"];
  ```

- **sparse-metadata** (info, +8): Missing or placeholder README, repository URL.

## Suggested text for an upstream report

The npm package `@supatype/cli` version `0.19.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- 'postinstall' script runs a shell, downloader or inline code at install time.
- Code downloads a file and then executes it or marks it executable.
- Missing or placeholder README, repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40supatype%2Fcli%400.19.0&package=npm%2F%40supatype%2Fcli%400.19.0

# Suspicious package report: `@generativereality/cctabs` 0.8.1 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@generativereality/cctabs` |
| Version | `0.8.1` |
| Ecosystem | npm |
| Risk score | 80 / 100 (high) |
| Published | 2026-12-03T17:46:48Z |
| Scanned | 2026-12-05T00:01:40Z |
| Registry page | https://www.npmjs.com/package/@generativereality/cctabs/v/0.8.1 |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it.

  Evidence in `package/dist/index.js`:

  ```text
  const expression = shell.posix ? "eval(Buffer.from(`" + encoded + "`,`base64`).toString())" : "eval(Buffer.from('" + encoded + "','base64').toString())";
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/index.js`:

  ```text
  hermes: "curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash",
  ```


## Suggested text for an upstream report

The npm package `@generativereality/cctabs` version `0.8.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40generativereality%2Fcctabs%400.8.1&package=npm%2F%40generativereality%2Fcctabs%400.8.1

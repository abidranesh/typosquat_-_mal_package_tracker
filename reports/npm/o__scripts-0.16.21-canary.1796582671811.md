# Suspicious package report: `@o/scripts` 0.16.21-canary.1796582671811 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@o/scripts` |
| Version | `0.16.21-canary.1796582671811` |
| Ecosystem | npm |
| Risk score | 83 / 100 (high) |
| Published | 2026-12-06T18:46:54Z |
| Scanned | 2026-12-08T03:06:47Z |
| Registry page | https://www.npmjs.com/package/@o/scripts/v/0.16.21-canary.1796582671811 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/src/helpers/multipass.ts`:

  ```text
  `multipass exec ${config.vmName} -- sh -c 'mkdir -p ~/.ssh && echo "${pubKey.trim()}" >> ~/.ssh/authorized_keys'`
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/src/helpers/uncloud-deploy.ts`:

  ```text
  `curl -fsS https://get.uncloud.run/install.sh | sh -s -- --version ${version}`,
  ```

- **sparse-metadata** (info, +8): Missing or placeholder description, README.

## Suggested text for an upstream report

The npm package `@o/scripts` version `0.16.21-canary.1796582671811` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Missing or placeholder description, README.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40o%2Fscripts%400.16.21-canary.1796582671811&package=npm%2F%40o%2Fscripts%400.16.21-canary.1796582671811

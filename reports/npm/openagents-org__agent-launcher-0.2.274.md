# Suspicious package report: `@openagents-org/agent-launcher` 0.2.274 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@openagents-org/agent-launcher` |
| Version | `0.2.274` |
| Ecosystem | npm |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-18T00:03:17Z |
| Scanned | 2026-12-19T15:53:17Z |
| Registry page | https://www.npmjs.com/package/@openagents-org/agent-launcher/v/0.2.274 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/src/paths.js`:

  ```text
  const npmrc = fs.readFileSync(path.join(HOME, '.npmrc'), 'utf-8');
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/src/install-preflight.js`:

  ```text
  command: 'curl -LsSf https://astral.sh/uv/install.sh | sh',
  ```


## Suggested text for an upstream report

The npm package `@openagents-org/agent-launcher` version `0.2.274` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40openagents-org%2Fagent-launcher%400.2.274&package=npm%2F%40openagents-org%2Fagent-launcher%400.2.274

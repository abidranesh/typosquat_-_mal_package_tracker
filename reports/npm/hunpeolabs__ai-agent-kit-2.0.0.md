# Suspicious package report: `@hunpeolabs/ai-agent-kit` 2.0.0 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@hunpeolabs/ai-agent-kit` |
| Version | `2.0.0` |
| Ecosystem | npm |
| Risk score | 90 / 100 (high) |
| Published | 2026-11-30T04:34:29Z |
| Scanned | 2026-12-01T12:22:56Z |
| Registry page | https://www.npmjs.com/package/@hunpeolabs/ai-agent-kit/v/2.0.0 |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/assets/enterprise-ai-agent-os/.ai/scripts/enforce_command_policy.py`:

  ```text
  (r"\b(curl|wget|iwr|Invoke-WebRequest)\b.*\|\s*(sh|bash|zsh|pwsh|powershell)\b", "download piped to execution"),
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `package/assets/enterprise-ai-agent-os/.ai/scripts/enforce_command_policy.py`:

  ```text
  (r"^\s*(env|printenv|set)\s*$", "environment dump may expose secrets"),
  ```

- **npm-install-hook** (medium, +25): 'postinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node dist/bin/postinstall.mjs"
  ```


## Suggested text for an upstream report

The npm package `@hunpeolabs/ai-agent-kit` version `2.0.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- Code serialises the whole process environment in a file that makes network calls.
- 'postinstall' script runs a bundled JavaScript file at install time.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40hunpeolabs%2Fai-agent-kit%402.0.0&package=npm%2F%40hunpeolabs%2Fai-agent-kit%402.0.0

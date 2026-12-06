# Suspicious package report: `agentverify` 2.1.6 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `agentverify` |
| Version | `2.1.6` |
| Ecosystem | npm |
| Risk score | 70 / 100 (high) |
| Published | 2026-12-04T14:01:42Z |
| Scanned | 2026-12-06T13:19:49Z |
| Registry page | https://www.npmjs.com/package/agentverify/v/2.1.6 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/dist/chunk-W5Q4WW26.mjs`:

  ```text
  var SECRET_FILE_LITERAL = /['"`](?:[^'"`\n]*[\\/])?(\.env(\.(?!example|sample|template|defaults)[\w-]+)?|\.envrc|id_(rsa|dsa|ecdsa|ed25519)|\.git-credentials|\.netrc|\.npmrc|\.pypirc|\.aws[\\/]creden…
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `package/dist/chunk-W5Q4WW26.mjs`:

  ```text
  { id: "dump-env", kind: "shell", pattern: /(^|[;&|]\s*)(printenv|env|set|export\s+-p|(Get-ChildItem|gci|dir|ls|Get-Item)\s+env:\\?\*?)\s*($|[|>;&])|\[Environment\]::GetEnvironmentVariables\(\)/i, dec…
  ```


## Suggested text for an upstream report

The npm package `agentverify` version `2.1.6` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code serialises the whole process environment in a file that makes network calls.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fagentverify%402.1.6&package=npm%2Fagentverify%402.1.6

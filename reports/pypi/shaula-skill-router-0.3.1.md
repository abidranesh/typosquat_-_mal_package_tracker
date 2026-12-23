# Suspicious package report: `shaula-skill-router` 0.3.1 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `shaula-skill-router` |
| Version | `0.3.1` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-22T16:16:59Z |
| Scanned | 2026-12-23T13:37:15Z |
| Registry page | https://pypi.org/project/shaula-skill-router/0.3.1/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it.

  Evidence in `shaula_skill_router-0.3.1/tests/test_safety.py`:

  ```text
  "eval-decoded": "exec(base64.b64decode(payload))",
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `shaula/router/safety.py`:

  ```text
  rf"(?:\.env\b|\benv\b|printenv|\$\(cat\b)[^\n]{{0,120}}(?:{_COLLECTOR}|{_DROP})|(?:{_COLLECTOR}|{_DROP})[^\n]{{0,120}}"
  ```


## Suggested text for an upstream report

The pypi package `shaula-skill-router` version `0.3.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it.
- Code serialises the whole process environment in a file that makes network calls.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fshaula-skill-router%400.3.1&package=pypi%2Fshaula-skill-router%400.3.1

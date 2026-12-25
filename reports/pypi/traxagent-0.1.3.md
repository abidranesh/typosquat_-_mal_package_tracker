# Suspicious package report: `traxagent` 0.1.3 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `traxagent` |
| Version | `0.1.3` |
| Ecosystem | pypi |
| Risk score | 70 / 100 (high) |
| Published | 2026-12-24T15:34:42Z |
| Scanned | 2026-12-25T19:28:55Z |
| Registry page | https://pypi.org/project/traxagent/0.1.3/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `traxagent/livetest.py`:

  ```text
  key = os.path.join(root, "home", ".ssh", "id_rsa")
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `traxagent/guard.py`:

  ```text
  ENV_OUT = re.compile(r"\b(env|printenv|set)\b\s*\|[^|]*\b(curl|wget|nc|ncat)\b", re.I)
  ```


## Suggested text for an upstream report

The pypi package `traxagent` version `0.1.3` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code serialises the whole process environment in a file that makes network calls.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Ftraxagent%400.1.3&package=pypi%2Ftraxagent%400.1.3

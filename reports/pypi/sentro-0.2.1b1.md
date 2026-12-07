# Suspicious package report: `sentro` 0.2.1b1 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `sentro` |
| Version | `0.2.1b1` |
| Ecosystem | pypi |
| Risk score | 95 / 100 (high) |
| Published | 2026-12-05T18:19:10Z |
| Scanned | 2026-12-07T02:50:16Z |
| Registry page | https://pypi.org/project/sentro/0.2.1b1/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 3 files)

  Evidence in `sentro-0.2.1b1/tests/conftest.py`:

  ```text
  "exec(base64.b64decode('aW1wb3J0IG9z'))\n"
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `sentro/scanners/_common.py`:

  ```text
  r"\b(whoami|hostname|ifconfig|ipconfig|printenv|systeminfo)\b|"
  ```

- **suspicious-endpoint** (medium, +20): URL with a raw IP address instead of a hostname.

  Evidence in `sentro-0.2.1b1/src/sentro/scanners/malicious_code.py`:

  ```text
  """urllib.request.urlopen("http://1.2.3.4/...") and similar."""
  ```


## Suggested text for an upstream report

The pypi package `sentro` version `0.2.1b1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 3 files)
- Code serialises the whole process environment in a file that makes network calls.
- URL with a raw IP address instead of a hostname.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fsentro%400.2.1b1&package=pypi%2Fsentro%400.2.1b1

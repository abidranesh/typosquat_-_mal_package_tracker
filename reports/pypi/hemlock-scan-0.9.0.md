# Suspicious package report: `hemlock-scan` 0.9.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `hemlock-scan` |
| Version | `0.9.0` |
| Ecosystem | pypi |
| Risk score | 80 / 100 (high) |
| Published | 2027-01-01T14:05:26Z |
| Scanned | 2027-01-02T16:59:34Z |
| Registry page | https://pypi.org/project/hemlock-scan/0.9.0/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 3 files)

  Evidence in `hemlock_scan-0.9.0/tests/test_parsing.py`:

  ```text
  "\"import base64; exec(base64.b64decode('cHJpbnQoMSk='))\"])")
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `hemlock/rules.py`:

  ```text
  r"(curl|wget|Invoke-WebRequest|iwr)\b[^\n|;]{0,200}[|;]\s*(sudo\s+)?(ba|z|d|)?sh\b"
  ```


## Suggested text for an upstream report

The pypi package `hemlock-scan` version `0.9.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 3 files)
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fhemlock-scan%400.9.0&package=pypi%2Fhemlock-scan%400.9.0

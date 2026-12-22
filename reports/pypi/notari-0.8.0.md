# Suspicious package report: `notari` 0.8.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `notari` |
| Version | `0.8.0` |
| Ecosystem | pypi |
| Risk score | 85 / 100 (high) |
| Published | 2026-12-21T13:05:52Z |
| Scanned | 2026-12-22T11:59:09Z |
| Registry page | https://pypi.org/project/notari/0.8.0/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 2 files)

  Evidence in `notari/code_scan.py`:

  ```text
  ``exec(base64.b64decode(...))`` obfuscated-payload pattern. A hit escalates
  ```

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `notari/policy.py`:

  ```text
  # quoted forms like `cat "$HOME/.aws/credentials"` that the original
  ```


## Suggested text for an upstream report

The pypi package `notari` version `0.8.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 2 files)
- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fnotari%400.8.0&package=pypi%2Fnotari%400.8.0

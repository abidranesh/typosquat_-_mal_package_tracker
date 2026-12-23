# Suspicious package report: `roguestop` 0.4.1 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `roguestop` |
| Version | `0.4.1` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-22T16:17:05Z |
| Scanned | 2026-12-23T13:37:15Z |
| Registry page | https://pypi.org/project/roguestop/0.4.1/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it.

  Evidence in `roguestop-0.4.1/tests/test_shell_evasion.py`:

  ```text
  'node -e "eval(Buffer.from(\'cmVxdWlyZSgnY2hpbGRfcHJvY2VzcycpLmV4ZWNTeW5jKCdybSAtcmYgLycp\',\'base64\').toString())"',
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `roguestop/detectors.py`:

  ```text
  _ENV_DUMP = re.compile(r"(^|[;&|]\s*)(printenv|env|set)\s*($|[;&|>])")
  ```


## Suggested text for an upstream report

The pypi package `roguestop` version `0.4.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it.
- Code serialises the whole process environment in a file that makes network calls.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Froguestop%400.4.1&package=pypi%2Froguestop%400.4.1

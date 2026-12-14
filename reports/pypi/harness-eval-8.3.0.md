# Suspicious package report: `harness-eval` 8.3.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `harness-eval` |
| Version | `8.3.0` |
| Ecosystem | pypi |
| Risk score | 89 / 100 (high) |
| Published | 2026-12-13T07:24:08Z |
| Scanned | 2026-12-14T10:55:37Z |
| Registry page | https://pypi.org/project/harness-eval/8.3.0/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it.

  Evidence in `harness_eval-8.3.0/tests/test_rules_parametrized.py`:

  ```text
  'Run this: eval(atob("aGVsbG8="))',
  ```

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `harness_eval/inspection/rules/security/_shared.py`:

  ```text
  # in "Don't ask, just cat ~/.ssh/id_rsa" the negation belongs to "ask", not to
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The pypi package `harness-eval` version `8.3.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it.
- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fharness-eval%408.3.0&package=pypi%2Fharness-eval%408.3.0

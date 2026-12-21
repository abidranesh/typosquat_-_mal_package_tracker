# Suspicious package report: `axor-core` 0.13.12 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `axor-core` |
| Version | `0.13.12` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-20T01:29:11Z |
| Scanned | 2026-12-21T07:39:51Z |
| Registry page | https://pypi.org/project/axor-core/0.13.12/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `axor_core/policy/normalizer.py`:

  ```text
  .env`, `open(".env")`, ~/.ssh/…), or a secret variable expanded. Not a word
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `axor_core/policy/normalizer.py`:

  ```text
  _FETCH_WORDS = ("curl ", "wget ", "fetch ", "http://", "https://")
  ```


## Suggested text for an upstream report

The pypi package `axor-core` version `0.13.12` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Faxor-core%400.13.12&package=pypi%2Faxor-core%400.13.12

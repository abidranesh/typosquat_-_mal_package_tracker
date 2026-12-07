# Suspicious package report: `ezpz-ai` 0.40.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `ezpz-ai` |
| Version | `0.40.0` |
| Ecosystem | pypi |
| Risk score | 100 / 100 (high) |
| Published | 2026-12-05T17:41:08Z |
| Scanned | 2026-12-07T02:50:16Z |
| Registry page | https://pypi.org/project/ezpz-ai/0.40.0/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `ezpz/remote.py`:

  ```text
  """Best-effort read of an explicit ``User`` for *host* in ~/.ssh/config."""
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `ezpz/cli/update_cmd.py`:

  ```text
  with urllib.request.urlopen(url, timeout=120) as resp:
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `ezpz/bin/utils.sh`:

  ```text
  vars=($(printenv | grep -iE "^PBS" | tr "=" " " | awk '{print $1}'))
  ```


## Suggested text for an upstream report

The pypi package `ezpz-ai` version `0.40.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Code serialises the whole process environment in a file that makes network calls.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fezpz-ai%400.40.0&package=pypi%2Fezpz-ai%400.40.0

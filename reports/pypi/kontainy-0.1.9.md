# Suspicious package report: `kontainy` 0.1.9 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `kontainy` |
| Version | `0.1.9` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-26T09:25:16Z |
| Scanned | 2026-12-27T13:49:29Z |
| Registry page | https://pypi.org/project/kontainy/0.1.9/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `kontainy/learn/topics/images.py`:

  ```text
  "`login` writes ~/.docker/config.json. Without a credential "
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `kontainy/core/registry.py`:

  ```text
  "`curl -sfL https://get.k3s.io | sh -`, which pipes a script from "
  ```


## Suggested text for an upstream report

The pypi package `kontainy` version `0.1.9` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fkontainy%400.1.9&package=pypi%2Fkontainy%400.1.9

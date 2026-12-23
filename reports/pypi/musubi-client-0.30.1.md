# Suspicious package report: `musubi-client` 0.30.1 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `musubi-client` |
| Version | `0.30.1` |
| Ecosystem | pypi |
| Risk score | 83 / 100 (high) |
| Published | 2026-12-22T03:14:41Z |
| Scanned | 2026-12-22T23:55:17Z |
| Registry page | https://pypi.org/project/musubi-client/0.30.1/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `musubi/mcp_hosts.py`:

  ```text
  # ~/.ssh/authorized_keys. Real host configs live under these shapes.
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `musubi_client-0.30.1/scripts/install.sh`:

  ```text
  # curl -sSL https://app.musubilabs.ai/install.sh | sh
  ```

- **sparse-metadata** (info, +8): Missing or placeholder README, repository URL.

## Suggested text for an upstream report

The pypi package `musubi-client` version `0.30.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Missing or placeholder README, repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fmusubi-client%400.30.1&package=pypi%2Fmusubi-client%400.30.1

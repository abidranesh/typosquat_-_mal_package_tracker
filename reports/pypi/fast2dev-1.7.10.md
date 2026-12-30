# Suspicious package report: `fast2dev` 1.7.10 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `fast2dev` |
| Version | `1.7.10` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-29T09:36:33Z |
| Scanned | 2026-12-30T08:43:04Z |
| Registry page | https://pypi.org/project/fast2dev/1.7.10/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `fast2dev-1.7.10/platform/utils/customer_data_platform_repository_operator.py`:

  ```text
  ssh_dir = os.path.join(self.temp_dir, '.ssh')
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `fast2dev-1.7.10/platform/deployers/clouds/google_cloud.py`:

  ```text
  self.logger.error(" curl https://sdk.cloud.google.com | bash")
  ```


## Suggested text for an upstream report

The pypi package `fast2dev` version `1.7.10` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Ffast2dev%401.7.10&package=pypi%2Ffast2dev%401.7.10

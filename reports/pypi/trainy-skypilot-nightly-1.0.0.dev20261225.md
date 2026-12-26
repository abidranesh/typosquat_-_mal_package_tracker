# Suspicious package report: `trainy-skypilot-nightly` 1.0.0.dev20261225 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `trainy-skypilot-nightly` |
| Version | `1.0.0.dev20261225` |
| Ecosystem | pypi |
| Risk score | 100 / 100 (high) |
| Published | 2026-12-25T17:20:04Z |
| Scanned | 2026-12-26T20:30:22Z |
| Registry page | https://pypi.org/project/trainy-skypilot-nightly/1.0.0.dev20261225/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `sky/provision/docker_utils.py`:

  ```text
  'cat /tmp/host_ssh_authorized_keys >> ~/.ssh/authorized_keys;'
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `sky/cloud_stores.py`:

  ```text
  'curl https://rclone.org/install.sh | sudo bash',
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `sky/provision/docker_utils.py`:

  ```text
  'printenv | while IFS=\'=\' read -r key value; do echo "export $key=\\\"$value\\\""; done > ' # pylint: disable=line-too-long
  ```

- **suspicious-endpoint** (medium, +20): URL with a raw IP address instead of a hostname.

  Evidence in `sky/backends/backend_utils.py`:

  ```text
  _TEST_IP_LIST = ['https://1.1.1.1', 'https://8.8.8.8']
  ```


## Suggested text for an upstream report

The pypi package `trainy-skypilot-nightly` version `1.0.0.dev20261225` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Code serialises the whole process environment in a file that makes network calls.
- URL with a raw IP address instead of a hostname.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Ftrainy-skypilot-nightly%401.0.0.dev20261225&package=pypi%2Ftrainy-skypilot-nightly%401.0.0.dev20261225

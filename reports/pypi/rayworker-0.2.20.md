# Suspicious package report: `rayworker` 0.2.20 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `rayworker` |
| Version | `0.2.20` |
| Ecosystem | pypi |
| Risk score | 70 / 100 (high) |
| Published | 2026-12-26T15:06:44Z |
| Scanned | 2026-12-27T18:50:26Z |
| Registry page | https://pypi.org/project/rayworker/0.2.20/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `rayworker/server.py`:

  ```text
  key_path = os.path.expanduser("~/.ssh/raytunnel_id_ed25519")
  ```

- **suspicious-endpoint** (medium, +30): Hardcoded ngrok tunnel in package code.

  Evidence in `rayworker-0.2.20/src/rayworker/server.py`:

  ```text
  Tunnel : https://abc123.ngrok-free.app
  ```


## Suggested text for an upstream report

The pypi package `rayworker` version `0.2.20` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Hardcoded ngrok tunnel in package code.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Frayworker%400.2.20&package=pypi%2Frayworker%400.2.20

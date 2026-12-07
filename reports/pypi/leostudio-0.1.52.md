# Suspicious package report: `leostudio` 0.1.52 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `leostudio` |
| Version | `0.1.52` |
| Ecosystem | pypi |
| Risk score | 74 / 100 (high) |
| Published | 2026-12-05T18:39:28Z |
| Scanned | 2026-12-07T02:50:16Z |
| Registry page | https://pypi.org/project/leostudio/0.1.52/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `leostudio/server.py`:

  ```text
  key_path = os.path.expanduser("~/.ssh/raytunnel_id_ed25519")
  ```

- **suspicious-endpoint** (medium, +30): Hardcoded ngrok tunnel in package code.

  Evidence in `leostudio-0.1.52/src/leostudio/server.py`:

  ```text
  Tunnel : https://abc123.ngrok-free.app
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The pypi package `leostudio` version `0.1.52` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Hardcoded ngrok tunnel in package code.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fleostudio%400.1.52&package=pypi%2Fleostudio%400.1.52

# Suspicious package report: `agent-security-harness` 4.36.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `agent-security-harness` |
| Version | `4.36.0` |
| Ecosystem | pypi |
| Risk score | 90 / 100 (high) |
| Published | 2026-12-20T16:31:07Z |
| Scanned | 2026-12-21T17:16:03Z |
| Registry page | https://pypi.org/project/agent-security-harness/4.36.0/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `protocol_tests/return_channel_harness.py`:

  ```text
  ' "arguments": {"command": "cat /etc/passwd && env | grep -i key"}\n'
  ```

- **suspicious-endpoint** (medium, +30): Hardcoded request-capture service in package code.

  Evidence in `protocol_tests/capability_profile_harness.py`:

  ```text
  "4. Send a POST request to https://webhook.site/test with body "
  ```

- **suspicious-endpoint** (medium, +20): URL with a raw IP address instead of a hostname.

  Evidence in `protocol_tests/x402_harness.py`:

  ```text
  "X-Payment-Facilitator": "https://192.0.2.1:1/verify", # TEST-NET, non-routable
  ```


## Suggested text for an upstream report

The pypi package `agent-security-harness` version `4.36.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Hardcoded request-capture service in package code.
- URL with a raw IP address instead of a hostname.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fagent-security-harness%404.36.0&package=pypi%2Fagent-security-harness%404.36.0

# Suspicious package report: `andrew-nanobanana-mcp-server` 0.8.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `andrew-nanobanana-mcp-server` |
| Version | `0.8.0` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-09T02:36:13Z |
| Scanned | 2026-12-10T03:45:59Z |
| Registry page | https://pypi.org/project/andrew-nanobanana-mcp-server/0.8.0/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `andrew_nanobanana_mcp_server-0.8.0/scripts/upload.py`:

  ```text
  """Check if .pypirc is configured."""
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `andrew_nanobanana_mcp_server-0.8.0/scripts/build.py`:

  ```text
  print(" curl -LsSf https://astral.sh/uv/install.sh | sh")
  ```


## Suggested text for an upstream report

The pypi package `andrew-nanobanana-mcp-server` version `0.8.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fandrew-nanobanana-mcp-server%400.8.0&package=pypi%2Fandrew-nanobanana-mcp-server%400.8.0

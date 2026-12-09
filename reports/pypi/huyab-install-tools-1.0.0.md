# Suspicious package report: `huyab-install-tools` 1.0.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `huyab-install-tools` |
| Version | `1.0.0` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-11-21T14:52:21Z |
| Scanned | 2026-11-23T01:54:32Z |
| Registry page | https://pypi.org/project/huyab-install-tools/1.0.0/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `install_tools/install-tools.sh`:

  ```text
  local config="$HOME/.ssh/config"

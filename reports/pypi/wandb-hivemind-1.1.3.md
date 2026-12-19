# Suspicious package report: `wandb-hivemind` 1.1.3 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `wandb-hivemind` |
| Version | `1.1.3` |
| Ecosystem | pypi |
| Risk score | 79 / 100 (high) |
| Published | 2026-12-17T22:17:49Z |
| Scanned | 2026-12-19T00:29:03Z |
| Registry page | https://pypi.org/project/wandb-hivemind/1.1.3/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `hivemind/cli/forager.py`:

  ```text
  directory = Path.home() / ".ssh"
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `hivemind/remote/acp_sync.py`:

  ```text
  DEVIN_INSTALL_COMMAND = "curl -fsSL https://cli.devin.ai/install.sh | bash"
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The pypi package `wandb-hivemind` version `1.1.3` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fwandb-hivemind%401.1.3&package=pypi%2Fwandb-hivemind%401.1.3

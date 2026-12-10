# Suspicious package report: `swe-mux` 0.4.4 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `swe-mux` |
| Version | `0.4.4` |
| Ecosystem | pypi |
| Risk score | 87 / 100 (high) |
| Published | 2026-12-09T03:02:36Z |
| Scanned | 2026-12-10T03:45:59Z |
| Registry page | https://pypi.org/project/swe-mux/0.4.4/ |
| Possibly imitating | `swe-rex` |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `swe_mux/approvals.py`:

  ```text
  #: subject *and* against raw Bash command text, because `cat ~/.ssh/id_rsa` is
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `swe_mux/prerequisites.py`:

  ```text
  "curl -LsSf https://astral.sh/uv/install.sh | sh",
  ```

- **typosquat** (low, +12): Name is 2 edit(s) from popular package 'swe-rex' (two edits apart).

## Suggested text for an upstream report

The pypi package `swe-mux` version `0.4.4` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Name is 2 edit(s) from popular package 'swe-rex' (two edits apart).

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fswe-mux%400.4.4&package=pypi%2Fswe-mux%400.4.4

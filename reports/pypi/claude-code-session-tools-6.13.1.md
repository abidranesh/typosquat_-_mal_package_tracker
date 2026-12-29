# Suspicious package report: `claude-code-session-tools` 6.13.1 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `claude-code-session-tools` |
| Version | `6.13.1` |
| Ecosystem | pypi |
| Risk score | 80 / 100 (high) |
| Published | 2026-12-28T12:54:01Z |
| Scanned | 2026-12-29T12:23:46Z |
| Registry page | https://pypi.org/project/claude-code-session-tools/6.13.1/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it.

  Evidence in `claude_code_session_tools-6.13.1/tests/test_bash_hard_deny_unreadable_code.py`:

  ```text
  ("python3 -c \"exec(__import__('base64').b64decode('aW1wb3J0'))\"", "decoder:b64decode"),
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `cc_session_tools/lib/bun_tools.py`:

  ```text
  BUN_INSTALL_COMMAND = "curl -fsSL https://bun.sh/install | bash"
  ```


## Suggested text for an upstream report

The pypi package `claude-code-session-tools` version `6.13.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fclaude-code-session-tools%406.13.1&package=pypi%2Fclaude-code-session-tools%406.13.1

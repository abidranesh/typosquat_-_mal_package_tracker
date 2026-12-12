# Suspicious package report: `claude-jacked` 0.117.1 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `claude-jacked` |
| Version | `0.117.1` |
| Ecosystem | pypi |
| Risk score | 80 / 100 (high) |
| Published | 2026-12-10T23:02:31Z |
| Scanned | 2026-12-12T02:55:24Z |
| Registry page | https://pypi.org/project/claude-jacked/0.117.1/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it.

  Evidence in `claude_jacked-0.117.1/jacked/service/preflight_probe.py`:

  ```text
  "exec(compile(base64.b64decode('"
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `claude_jacked-0.117.1/uninstall.sh`:

  ```text
  # Usage: curl -sSL https://raw.githubusercontent.com/jackneil/claude-jacked/master/uninstall.sh | bash
  ```


## Suggested text for an upstream report

The pypi package `claude-jacked` version `0.117.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fclaude-jacked%400.117.1&package=pypi%2Fclaude-jacked%400.117.1

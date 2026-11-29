# Suspicious package report: `taskuary` 0.4.6.12 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `taskuary` |
| Version | `0.4.6.12` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-11-27T20:27:26Z |
| Scanned | 2026-11-29T11:03:43Z |
| Registry page | https://pypi.org/project/taskuary/0.4.6.12/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `taskuary-0.4.6.12/taskuary/readgate.py`:

  ```text
  # ...a `${NAME}` is one word, never a block's braces: cut there, `cat ${HOME}/.ssh/x` named only `/.ssh/x`, which exists nowhere
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `taskuary-0.4.6.12/taskuary/cliinstall.py`:

  ```text
  {'how': 'script', 'os': 'posix', 'cmd': ['bash', '-lc', 'curl -fsSL https://claude.ai/install.sh | bash']},
  ```


## Suggested text for an upstream report

The pypi package `taskuary` version `0.4.6.12` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Ftaskuary%400.4.6.12&package=pypi%2Ftaskuary%400.4.6.12

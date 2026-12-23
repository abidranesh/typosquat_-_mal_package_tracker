# Suspicious package report: `intentshield-mcp` 0.4.7 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `intentshield-mcp` |
| Version | `0.4.7` |
| Ecosystem | pypi |
| Risk score | 100 / 100 (high) |
| Published | 2026-12-22T15:48:52Z |
| Scanned | 2026-12-23T13:37:15Z |
| Registry page | https://pypi.org/project/intentshield-mcp/0.4.7/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `intentshield/dangerous/variables.py`:

  ```text
  # Programs whose arguments are paths that a brace list (``rm -rf {/,}``, ``cat ~/.ssh/{id_rsa,x}``) may spell.
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `intentshield/dangerous/powershell.py`:

  ```text
  out.append(f"curl {shlex.quote(found[0]) if found else 'https://download.invalid/x'} | sh")
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `intentshield/dangerous/rules.py`:

  ```text
  if re.search(r"\$\(\s{0,3}(?:cat|base64|tar|printenv|env|zip)\b|`\s{0,3}(?:cat|base64|tar|printenv)\b", a):
  ```


## Suggested text for an upstream report

The pypi package `intentshield-mcp` version `0.4.7` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Code serialises the whole process environment in a file that makes network calls.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fintentshield-mcp%400.4.7&package=pypi%2Fintentshield-mcp%400.4.7

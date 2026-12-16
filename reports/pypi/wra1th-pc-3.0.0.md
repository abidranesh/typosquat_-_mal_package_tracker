# Suspicious package report: `wra1th-pc` 3.0.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `wra1th-pc` |
| Version | `3.0.0` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-15T23:28:08Z |
| Scanned | 2026-12-16T22:43:48Z |
| Registry page | https://pypi.org/project/wra1th-pc/3.0.0/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `wra1th/toolbox.py`:

  ```text
  folder = Path.home() / ".ssh"
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `wra1th/readers/textfind.py`:

  ```text
  ("command", re.compile(r"(?i)\b(?:powershell|cmd\.exe|wscript|mshta|rundll32|regsvr32|certutil|bitsadmin|schtasks|curl|wget|bash -c)\b.{3,}")),
  ```


## Suggested text for an upstream report

The pypi package `wra1th-pc` version `3.0.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fwra1th-pc%403.0.0&package=pypi%2Fwra1th-pc%403.0.0

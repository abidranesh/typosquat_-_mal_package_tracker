# Suspicious package report: `wra1th-pc` 3.0.3 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `wra1th-pc` |
| Version | `3.0.3` |
| Ecosystem | pypi |
| Risk score | 95 / 100 (high) |
| Published | 2026-12-16T09:48:25Z |
| Scanned | 2026-12-17T09:40:06Z |
| Registry page | https://pypi.org/project/wra1th-pc/3.0.3/ |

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

- **binary-dropper** (medium, +20): Compiled executable or library in a package that is not declared as native.

  Evidence in `wra1th/wra1th_fast.dll`:

  ```text
  wra1th/wra1th_fast.dll (Windows PE), wra1th/wra1th_fast.dylib (binary by extension), wra1th_pc-3.0.3/wra1th/wra1th_fast.dll (Windows PE) and 1 more
  ```


## Suggested text for an upstream report

The pypi package `wra1th-pc` version `3.0.3` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Compiled executable or library in a package that is not declared as native.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fwra1th-pc%403.0.3&package=pypi%2Fwra1th-pc%403.0.3

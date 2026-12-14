# Suspicious package report: `myosa-agent` 6.4.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `myosa-agent` |
| Version | `6.4.0` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-13T06:44:35Z |
| Scanned | 2026-12-14T10:55:37Z |
| Registry page | https://pypi.org/project/myosa-agent/6.4.0/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `myosa.py`:

  ```text
  return {"ports": sorted(p for _, p in listening("t")), "passwd": fhash("/etc/passwd"),
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `myosa_launcher.py`:

  ```text
  " curl -fsSL https://raw.githubusercontent.com/reinhald90/Myosa-Agent/main/install.sh | bash\n"
  ```


## Suggested text for an upstream report

The pypi package `myosa-agent` version `6.4.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fmyosa-agent%406.4.0&package=pypi%2Fmyosa-agent%406.4.0

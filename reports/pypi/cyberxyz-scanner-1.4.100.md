# Suspicious package report: `cyberxyz-scanner` 1.4.100 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `cyberxyz-scanner` |
| Version | `1.4.100` |
| Ecosystem | pypi |
| Risk score | 100 / 100 (high) |
| Published | 2026-12-23T16:05:35Z |
| Scanned | 2026-12-24T13:42:21Z |
| Registry page | https://pypi.org/project/cyberxyz-scanner/1.4.100/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 2 files)

  Evidence in `xyz_cli/inventory_extra.py`:

  ```text
  (_re.compile(r"eval\s*\(\s*atob\s*\("), "eval(atob()) - base64 code loader"),
  ```

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `xyz_cli/ci_protect.py`:

  ```text
  or os.path.join(os.path.expanduser("~"), ".npmrc"))
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `xyz_cli/disk_access.py`:

  ```text
  INSTALL_PKG_COMMAND = "curl -fsSL https://cyberxyz.io/install.sh | sh -s -- --pkg"
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The pypi package `cyberxyz-scanner` version `1.4.100` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 2 files)
- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fcyberxyz-scanner%401.4.100&package=pypi%2Fcyberxyz-scanner%401.4.100

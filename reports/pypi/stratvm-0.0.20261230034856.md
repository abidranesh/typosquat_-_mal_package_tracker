# Suspicious package report: `stratvm` 0.0.20261230034856 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `stratvm` |
| Version | `0.0.20261230034856` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-30T03:49:44Z |
| Scanned | 2026-12-31T03:08:39Z |
| Registry page | https://pypi.org/project/stratvm/0.0.20261230034856/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `stratvm/host/ops.py`:

  ```text
  destination = Path(authorized_keys or Path.home() / ".ssh" / "authorized_keys")
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `stratvm/host/doctor.py`:

  ```text
  TAILSCALE_LINUX_INSTALL = "curl -fsSL https://tailscale.com/install.sh | sh"
  ```


## Suggested text for an upstream report

The pypi package `stratvm` version `0.0.20261230034856` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fstratvm%400.0.20261230034856&package=pypi%2Fstratvm%400.0.20261230034856

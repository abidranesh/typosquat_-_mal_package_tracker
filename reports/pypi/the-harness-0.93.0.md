# Suspicious package report: `the-harness` 0.93.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `the-harness` |
| Version | `0.93.0` |
| Ecosystem | pypi |
| Risk score | 80 / 100 (high) |
| Published | 2026-12-17T02:04:37Z |
| Scanned | 2026-12-17T23:56:27Z |
| Registry page | https://pypi.org/project/the-harness/0.93.0/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 2 files)

  Evidence in `the_harness-0.93.0/tests/test_app_ssh_parity.py`:

  ```text
  [sys.executable, "-u", "-c", "import base64,sys;exec(base64.b64decode(sys.stdin.readline()))"],
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `harness/providers.py`:

  ```text
  else "curl -fsSL https://antigravity.google/cli/install.sh | bash",
  ```


## Suggested text for an upstream report

The pypi package `the-harness` version `0.93.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 2 files)
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fthe-harness%400.93.0&package=pypi%2Fthe-harness%400.93.0

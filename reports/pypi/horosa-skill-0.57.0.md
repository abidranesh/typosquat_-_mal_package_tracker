# Suspicious package report: `horosa-skill` 0.57.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `horosa-skill` |
| Version | `0.57.0` |
| Ecosystem | pypi |
| Risk score | 77 / 100 (high) |
| Published | 2026-12-19T03:02:23Z |
| Scanned | 2026-12-20T14:25:50Z |
| Registry page | https://pypi.org/project/horosa-skill/0.57.0/ |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `horosa_skill/surfaces/doctor.py`:

  ```text
  "fix": "curl -LsSf https://astral.sh/uv/install.sh | sh（Windows：`irm https://astral.sh/uv/install.ps1 | iex`），或设 HOROSA_UV_BIN。",
  ```

- **python-install-code** (medium, +30): A .pth file contains an executable import line that runs on every Python start-up.

  Evidence in `horosa_skill/runtime/templates/windows/python/horosa_app_control.pth`:

  ```text
  import _horosa_app_control
  ```

- **obfuscation** (low, +8): Long base64 or hex blob embedded in source code.

  Evidence in `horosa_skill/engine/client.py`:

  ```text
  902563E4F9348E8366C0939BAB48D4403AA7CCD933EECF899265228512C4B72F2E30084B7CADF97132D0882A51FB814E5ADD82D676CFCFBC22ECDDCFACE8D4444BC60B5B30A53EB933321BA2FB9AA69727C03A5E6A90BDAB5895A8E179FF24CF9B0F66A…
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The pypi package `horosa-skill` version `0.57.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- A .pth file contains an executable import line that runs on every Python start-up.
- Long base64 or hex blob embedded in source code.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fhorosa-skill%400.57.0&package=pypi%2Fhorosa-skill%400.57.0

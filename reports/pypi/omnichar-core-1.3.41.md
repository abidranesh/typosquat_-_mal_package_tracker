# Suspicious package report: `omnichar-core` 1.3.41 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `omnichar-core` |
| Version | `1.3.41` |
| Ecosystem | pypi |
| Risk score | 84 / 100 (high) |
| Published | 2026-12-11T12:23:58Z |
| Scanned | 2026-12-12T17:59:39Z |
| Registry page | https://pypi.org/project/omnichar-core/1.3.41/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it.

  Evidence in `omnichar_core-1.3.41/tests/test_extension_scanner.py`:

  ```text
  exec(base64.b64decode("cHJpbnQoJ2hpJyk="))
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `inline_core/extensions/tools.py`:

  ```text
  return "Install it with: curl -LsSf https://astral.sh/uv/install.sh | sh"
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The pypi package `omnichar-core` version `1.3.41` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it.
- Code downloads a file and then executes it or marks it executable.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fomnichar-core%401.3.41&package=pypi%2Fomnichar-core%401.3.41

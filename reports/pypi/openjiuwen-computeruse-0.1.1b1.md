# Suspicious package report: `openjiuwen-computeruse` 0.1.1b1 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `openjiuwen-computeruse` |
| Version | `0.1.1b1` |
| Ecosystem | pypi |
| Risk score | 74 / 100 (high) |
| Published | 2026-12-19T03:25:14Z |
| Scanned | 2026-12-20T14:25:50Z |
| Registry page | https://pypi.org/project/openjiuwen-computeruse/0.1.1b1/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 2 files)

  Evidence in `computer_use_native_tools/remote_backend.py`:

  ```text
  command = f"{python} -c \"import base64;exec(base64.b64decode('{encoded}'))\""
  ```

- **python-install-code** (medium, +25): setup.py subprocess.run() starts a process at install time.

  Evidence in `openjiuwen_computeruse-0.1.1b1/setup.py:186`:

  ```text
  subprocess.run(
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The pypi package `openjiuwen-computeruse` version `0.1.1b1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 2 files)
- setup.py subprocess.run() starts a process at install time.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fopenjiuwen-computeruse%400.1.1b1&package=pypi%2Fopenjiuwen-computeruse%400.1.1b1

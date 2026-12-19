# Suspicious package report: `sassquatch` 1.1.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `sassquatch` |
| Version | `1.1.0` |
| Ecosystem | pypi |
| Risk score | 89 / 100 (high) |
| Published | 2026-12-18T09:58:49Z |
| Scanned | 2026-12-19T15:53:17Z |
| Registry page | https://pypi.org/project/sassquatch/1.1.0/ |

## Indicators

- **python-install-code** (medium, +25): setup.py subprocess.check_output() starts a process at install time.

  Evidence in `sassquatch-1.1.0/setup.py:30`:

  ```text
  ldd_output = subprocess.check_output(
  ```

- **python-install-code** (medium, +25): setup.py urllib.request.Request() opens a network connection at install time.

  Evidence in `sassquatch-1.1.0/setup.py:75`:

  ```text
  req = urllib.request.Request(url, headers={"User-Agent": "Python urllib"})
  ```

- **binary-dropper** (medium, +20): Compiled executable or library in a package that is not declared as native.

  Evidence in `sassquatch/vendor/dart-sass/src/dart`:

  ```text
  sassquatch/vendor/dart-sass/src/dart (ELF), sassquatch/vendor/dart-sass/src/sass.snapshot (ELF)
  ```

- **python-install-code** (low, +15): setup.py class DownloadDependencyCommand overrides the 'setuptools.command.install.install' command at install time.

  Evidence in `sassquatch-1.1.0/setup.py:162`:

  ```text
  class DownloadDependencyCommand(install):
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The pypi package `sassquatch` version `1.1.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- setup.py subprocess.check_output() starts a process at install time.
- setup.py urllib.request.Request() opens a network connection at install time.
- Compiled executable or library in a package that is not declared as native.
- setup.py class DownloadDependencyCommand overrides the 'setuptools.command.install.install' command at install time.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fsassquatch%401.1.0&package=pypi%2Fsassquatch%401.1.0

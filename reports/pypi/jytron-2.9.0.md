# Suspicious package report: `jytron` 2.9.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `jytron` |
| Version | `2.9.0` |
| Ecosystem | pypi |
| Risk score | 72 / 100 (high) |
| Published | 2026-12-31T12:21:34Z |
| Scanned | 2027-01-01T16:08:21Z |
| Registry page | https://pypi.org/project/jytron/2.9.0/ |
| Possibly imitating | `cython` |

## Indicators

- **python-install-code** (medium, +25): setup.py subprocess.run() starts a process at install time.

  Evidence in `jytron-2.9.0/setup.py:100`:

  ```text
  res = subprocess.run(cmd, cwd=str(ROOT))
  ```

- **new-publisher-similar-name** (medium, +20): Recently created package from a publisher with little history, with a name similar to popular package 'cython'.
- **python-install-code** (low, +15): setup.py class DevelopWithNative overrides the 'setuptools.command.develop.develop' command at install time.

  Evidence in `jytron-2.9.0/setup.py:135`:

  ```text
  class DevelopWithNative(_develop):
  ```

- **typosquat** (low, +12): Name is 2 edit(s) from popular package 'cython' (two edits apart).

## Suggested text for an upstream report

The pypi package `jytron` version `2.9.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- setup.py subprocess.run() starts a process at install time.
- Recently created package from a publisher with little history, with a name similar to popular package 'cython'.
- setup.py class DevelopWithNative overrides the 'setuptools.command.develop.develop' command at install time.
- Name is 2 edit(s) from popular package 'cython' (two edits apart).

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fjytron%402.9.0&package=pypi%2Fjytron%402.9.0

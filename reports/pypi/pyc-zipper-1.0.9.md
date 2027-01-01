# Suspicious package report: `pyc-zipper` 1.0.9 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `pyc-zipper` |
| Version | `1.0.9` |
| Ecosystem | pypi |
| Risk score | 76 / 100 (high) |
| Published | 2026-12-31T18:27:04Z |
| Scanned | 2027-01-01T22:24:07Z |
| Registry page | https://pypi.org/project/pyc-zipper/1.0.9/ |
| Possibly imitating | `pyclipper` |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it.

  Evidence in `pyc_zipper-1.0.9/pyc_zipper/compress.py`:

  ```text
  exec(marshal.loads({comp_module.__name__}.decompress(b'')))""","","exec"))
  ```

- **python-install-code** (medium, +25): setup.py subprocess.run() starts a process at install time.

  Evidence in `pyc_zipper-1.0.9/setup.py:17`:

  ```text
  result=subprocess.run(shlex.split(cmd))
  ```

- **typosquat** (low, +6): Name is 2 edit(s) from popular package 'pyclipper' (two edits apart).

## Suggested text for an upstream report

The pypi package `pyc-zipper` version `1.0.9` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it.
- setup.py subprocess.run() starts a process at install time.
- Name is 2 edit(s) from popular package 'pyclipper' (two edits apart).

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fpyc-zipper%401.0.9&package=pypi%2Fpyc-zipper%401.0.9

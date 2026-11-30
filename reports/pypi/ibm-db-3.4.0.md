# Suspicious package report: `ibm-db` 3.4.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `ibm-db` |
| Version | `3.4.0` |
| Ecosystem | pypi |
| Risk score | 95 / 100 (high) |
| Published | 2026-11-29T19:52:33Z |
| Scanned | 2026-11-30T23:45:02Z |
| Registry page | https://pypi.org/project/ibm-db/3.4.0/ |

## Indicators

- **python-install-code** (medium, +30): A .pth file contains an executable import line that runs on every Python start-up.

  Evidence in `ibm_db-3.4.0/ibm_db_dll.pth`:

  ```text
  import _ibm_db_register_dll
  ```

- **python-install-code** (medium, +25): setup.py subprocess.getstatusoutput() starts a process at install time.

  Evidence in `ibm_db-3.4.0/setup.py:94`:

  ```text
  status,output = subprocess.getstatusoutput('db2cli validate')
  ```

- **python-install-code** (medium, +25): setup.py urllib2.urlopen() opens a network connection at install time.

  Evidence in `ibm_db-3.4.0/setup.py:244`:

  ```text
  file_stream = BytesIO(request.urlopen(url, context=context).read())
  ```

- **python-install-code** (low, +15): setup.py class PostInstall overrides the 'setuptools.command.install.install' command at install time.

  Evidence in `ibm_db-3.4.0/setup.py:155`:

  ```text
  class PostInstall(install):
  ```


## Suggested text for an upstream report

The pypi package `ibm-db` version `3.4.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- A .pth file contains an executable import line that runs on every Python start-up.
- setup.py subprocess.getstatusoutput() starts a process at install time.
- setup.py urllib2.urlopen() opens a network connection at install time.
- setup.py class PostInstall overrides the 'setuptools.command.install.install' command at install time.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fibm-db%403.4.0&package=pypi%2Fibm-db%403.4.0

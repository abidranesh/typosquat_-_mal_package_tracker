# Suspicious package report: `patriot-shield` 0.6.5 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `patriot-shield` |
| Version | `0.6.5` |
| Ecosystem | pypi |
| Risk score | 80 / 100 (high) |
| Published | 2026-12-20T01:40:37Z |
| Scanned | 2026-12-21T07:39:51Z |
| Registry page | https://pypi.org/project/patriot-shield/0.6.5/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 2 files)

  Evidence in `patriot_shield-0.6.5/tests/test_engine_and_cli.py`:

  ```text
  "import base64; exec(base64.b64decode('cHJpbnQoMSk='))\n",
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `patriot_shield/rules.py`:

  ```text
  r"\b(curl|wget|iwr|irm|Invoke-WebRequest|Invoke-RestMethod|certutil|bitsadmin|Start-BitsTransfer)\b"
  ```


## Suggested text for an upstream report

The pypi package `patriot-shield` version `0.6.5` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 2 files)
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fpatriot-shield%400.6.5&package=pypi%2Fpatriot-shield%400.6.5

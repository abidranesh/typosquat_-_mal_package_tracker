# Suspicious package report: `repovet` 2.0.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `repovet` |
| Version | `2.0.0` |
| Ecosystem | pypi |
| Risk score | 100 / 100 (high) |
| Published | 2026-12-24T11:26:45Z |
| Scanned | 2026-12-25T13:35:40Z |
| Registry page | https://pypi.org/project/repovet/2.0.0/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 3 files)

  Evidence in `repovet-2.0.0/tests/test_v2_behavior_agents.py`:

  ```text
  "packer.js": "eval(function(p,a,c,k,e,d){return p}('a',1,1,'x'.split('|'),0,{}))\n",
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `repovet/surfaces/autorun.py`:

  ```text
  r"\b(?:curl|wget|fetch|certutil|bitsadmin|iwr|irm|invoke-webrequest|invoke-restmethod"
  ```

- **suspicious-endpoint** (medium, +30): Hardcoded paste or file-drop host in package code.

  Evidence in `repovet-2.0.0/src/repovet/surfaces/behavior.py`:

  ```text
  "pastebin.com/raw",
  ```


## Suggested text for an upstream report

The pypi package `repovet` version `2.0.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 3 files)
- Code downloads a file and then executes it or marks it executable.
- Hardcoded paste or file-drop host in package code.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Frepovet%402.0.0&package=pypi%2Frepovet%402.0.0

# Suspicious package report: `vega-cli` 0.1.5 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `vega-cli` |
| Version | `0.1.5` |
| Ecosystem | pypi |
| Risk score | 79 / 100 (high) |
| Published | 2026-11-29T19:23:10Z |
| Scanned | 2026-11-30T23:45:02Z |
| Registry page | https://pypi.org/project/vega-cli/0.1.5/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 2 files)

  Evidence in `vega_cli/providers/common/unpack.py`:

  ```text
  """Pure-Python Dean Edwards JS packer unpacker (eval(function(p,a,c,k,e,d){...}))."""
  ```

- **suspicious-endpoint** (medium, +30): Hardcoded paste or file-drop host in package code.

  Evidence in `vega_cli-0.1.5/vega_cli/providers/common/extractors/gofile.py`:

  ```text
  "https://gofile.io/js/wt.obf.js",
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The pypi package `vega-cli` version `0.1.5` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 2 files)
- Hardcoded paste or file-drop host in package code.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fvega-cli%400.1.5&package=pypi%2Fvega-cli%400.1.5

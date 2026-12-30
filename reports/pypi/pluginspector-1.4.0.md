# Suspicious package report: `pluginspector` 1.4.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `pluginspector` |
| Version | `1.4.0` |
| Ecosystem | pypi |
| Risk score | 85 / 100 (high) |
| Published | 2026-12-29T09:32:33Z |
| Scanned | 2026-12-30T08:43:04Z |
| Registry page | https://pypi.org/project/pluginspector/1.4.0/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it.

  Evidence in `pluginspector-1.4.0/tests/code/test_js.py`:

  ```text
  assert rules("new Function(atob(s))();\n") == ["CA5"]
  ```

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `pluginspector/code/python.py`:

  ```text
  out.add(Source.CREDENTIAL_FILE) # what `cat ~/.netrc` printed
  ```


## Suggested text for an upstream report

The pypi package `pluginspector` version `1.4.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it.
- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fpluginspector%401.4.0&package=pypi%2Fpluginspector%401.4.0

# Suspicious package report: `smolny-provider-client` 0.9.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `smolny-provider-client` |
| Version | `0.9.0` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-02T09:40:05Z |
| Scanned | 2026-12-03T13:22:14Z |
| Registry page | https://pypi.org/project/smolny-provider-client/0.9.0/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `browser_session.py`:

  ```text
  launchers = (os.fsencode(CHROME), b"/opt/google/chrome/google-chrome", b"/opt/google/chrome/chrome")
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `agent_presets.py`:

  ```text
  "command -v node >/dev/null 2>&1 || (curl -fsSL https://deb.nodesource.com/setup_22.x | bash - && apt-get install -y nodejs)",
  ```


## Suggested text for an upstream report

The pypi package `smolny-provider-client` version `0.9.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fsmolny-provider-client%400.9.0&package=pypi%2Fsmolny-provider-client%400.9.0

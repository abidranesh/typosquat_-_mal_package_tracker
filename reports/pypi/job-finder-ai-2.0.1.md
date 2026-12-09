# Suspicious package report: `job-finder-ai` 2.0.1 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `job-finder-ai` |
| Version | `2.0.1` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-12-08T12:33:33Z |
| Scanned | 2026-12-09T12:40:35Z |
| Registry page | https://pypi.org/project/job-finder-ai/2.0.1/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `backend/services/browser_use_agent.py`:

  ```text
  items = ["Local State", "Default/Preferences", "Default/Cookies", "Default/Login Data",
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `backend/static_frontend/assets/DesktopAppPage-BNdHl8y0.js`:

  ```text
  import{i as e,o as t,s as n,t as r}from"./index-jUEOdPEE.js";var i=n(t(),1),a=e(),o=`https://github.com/AkhilBaja3005/job-finder/releases/download/desktop-latest/`,s=`curl -fsSL https://raw.githubuse…
  ```


## Suggested text for an upstream report

The pypi package `job-finder-ai` version `2.0.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fjob-finder-ai%402.0.1&package=pypi%2Fjob-finder-ai%402.0.1

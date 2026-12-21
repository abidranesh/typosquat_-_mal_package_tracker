# Suspicious package report: `@gaunt-sloth/core` 2.6.1 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@gaunt-sloth/core` |
| Version | `2.6.1` |
| Ecosystem | npm |
| Risk score | 100 / 100 (high) |
| Published | 2026-12-20T08:23:26Z |
| Scanned | 2026-12-21T23:44:31Z |
| Registry page | https://www.npmjs.com/package/@gaunt-sloth/core/v/2.6.1 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/dist/core/shell/hardline.js`:

  ```text
  * between the halves. So `ssh-keygen -f ~/.ssh/id_ed25519 && curl https://api.github.com/…` is
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/core/shell/openWorld.d.ts`:

  ```text
  * actually resolved. A composed fetch (`curl … | sh`, `cat .env | curl …`) is therefore **not
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `package/dist/core/shell/openWorld.d.ts`:

  ```text
  * actually resolved. A composed fetch (`curl … | sh`, `cat .env | curl …`) is therefore **not
  ```

- **sparse-metadata** (info, +4): Missing or placeholder README.

## Suggested text for an upstream report

The npm package `@gaunt-sloth/core` version `2.6.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Code serialises the whole process environment in a file that makes network calls.
- Missing or placeholder README.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40gaunt-sloth%2Fcore%402.6.1&package=npm%2F%40gaunt-sloth%2Fcore%402.6.1

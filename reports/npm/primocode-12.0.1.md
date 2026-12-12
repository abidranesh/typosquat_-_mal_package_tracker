# Suspicious package report: `primocode` 12.0.1 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `primocode` |
| Version | `12.0.1` |
| Ecosystem | npm |
| Risk score | 79 / 100 (high) |
| Published | 2026-12-10T15:49:03Z |
| Scanned | 2026-12-12T02:55:24Z |
| Registry page | https://www.npmjs.com/package/primocode/v/12.0.1 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/lib/permission/protecao.js`:

  ```text
  || /^(credentials?|service-account.*|secrets?)\.(json|ya?ml)$/i.test(nome) || nome === '.npmrc' || nome === '.netrc';
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/lib/voz/xtts-local.js`:

  ```text
  if (!uv) return { falta: 'falta o uv (curl -LsSf https://astral.sh/uv/install.sh | sh)' };
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The npm package `primocode` version `12.0.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fprimocode%4012.0.1&package=npm%2Fprimocode%4012.0.1

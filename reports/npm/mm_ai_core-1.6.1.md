# Suspicious package report: `mm_ai_core` 1.6.1 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `mm_ai_core` |
| Version | `1.6.1` |
| Ecosystem | npm |
| Risk score | 79 / 100 (high) |
| Published | 2026-12-04T07:26:26Z |
| Scanned | 2026-12-05T22:52:05Z |
| Registry page | https://www.npmjs.com/package/mm_ai_core/v/1.6.1 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/test.js`:

  ```text
  assert.equal(isSafeEntry('/etc/passwd'), false);
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/test.js`:

  ```text
  fs.writeFileSync(path.join(ok, 'c.js'), 'fetch("/x")');
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The npm package `mm_ai_core` version `1.6.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fmm_ai_core%401.6.1&package=npm%2Fmm_ai_core%401.6.1

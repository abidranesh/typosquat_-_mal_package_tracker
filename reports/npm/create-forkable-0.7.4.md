# Suspicious package report: `create-forkable` 0.7.4 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `create-forkable` |
| Version | `0.7.4` |
| Ecosystem | npm |
| Risk score | 84 / 100 (high) |
| Published | 2026-12-10T15:46:41Z |
| Scanned | 2026-12-12T02:55:24Z |
| Registry page | https://www.npmjs.com/package/create-forkable/v/0.7.4 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/templates/searchable/server/scripts/smoke-mcp.ts`:

  ```text
  await bad("cat /../../etc/passwd", /No such path/, "no path leaves the tree");
  ```

- **suspicious-endpoint** (medium, +20): URL with a raw IP address instead of a hostname.

  Evidence in `package/templates/remail/server/scripts/smoke-pass2.ts`:

  ```text
  news("t-u-ip", "Odd List <news@oddlist.example>", { "List-Unsubscribe": "<https://203.0.113.9/unsubscribe/dana>", "List-Unsubscribe-Post": "List-Unsubscribe=One-Click" });
  ```

- **binary-dropper** (medium, +20): Compiled executable or library in a package that is not declared as native.

  Evidence in `package/templates/searchable/packages/pgvector/prebuilt/darwin-universal/lib/vector.dylib`:

  ```text
  package/templates/searchable/packages/pgvector/prebuilt/darwin-universal/lib/vector.dylib (binary by extension), package/templates/searchable/packages/pgvector/prebuilt/linux-arm64/lib/vector.so (ELF…
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The npm package `create-forkable` version `0.7.4` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- URL with a raw IP address instead of a hostname.
- Compiled executable or library in a package that is not declared as native.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fcreate-forkable%400.7.4&package=npm%2Fcreate-forkable%400.7.4

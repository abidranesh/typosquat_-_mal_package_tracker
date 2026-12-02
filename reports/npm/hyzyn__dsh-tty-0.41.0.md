# Suspicious package report: `@hyzyn/dsh-tty` 0.41.0 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@hyzyn/dsh-tty` |
| Version | `0.41.0` |
| Ecosystem | npm |
| Risk score | 80 / 100 (high) |
| Published | 2026-12-01T04:19:02Z |
| Scanned | 2026-12-02T11:06:20Z |
| Registry page | https://www.npmjs.com/package/@hyzyn/dsh-tty/v/0.41.0 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/lib/index.js`:

  ```text
  const text = readFileSync(expandHome('~/.ssh/config'), 'utf8');
  ```

- **obfuscation** (medium, +20): Strings are assembled from long character-code chains.

  Evidence in `package/client.js`:

  ```text
  WARNING: This link could potentially be dangerous`)){let f=window.open();if(f){try{f.opener=null}catch{}f.location.href=c}else console.warn("Opening link blocked as opener could not be cleared")}}i.O…
  ```

- **suspicious-endpoint** (medium, +20): URL with a raw IP address instead of a hostname.

  Evidence in `package/scripts/preview/harness.js`:

  ```text
  window.__DSH_TRANSPORT__ = { streamBaseUrl: 'http://203.0.113.7:3082' }
  ```


## Suggested text for an upstream report

The npm package `@hyzyn/dsh-tty` version `0.41.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Strings are assembled from long character-code chains.
- URL with a raw IP address instead of a hostname.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40hyzyn%2Fdsh-tty%400.41.0&package=npm%2F%40hyzyn%2Fdsh-tty%400.41.0

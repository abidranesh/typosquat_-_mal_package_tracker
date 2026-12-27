# Suspicious package report: `dsh-yt-downloader` 1.2.2 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `dsh-yt-downloader` |
| Version | `1.2.2` |
| Ecosystem | npm |
| Risk score | 80 / 100 (high) |
| Published | 2026-12-25T08:22:50Z |
| Scanned | 2026-12-27T06:17:41Z |
| Registry page | https://www.npmjs.com/package/dsh-yt-downloader/v/1.2.2 |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/vendor/yt_dlp/cookies.py`:

  ```text
  path = _newest(_find_files(browser_root, 'Local State', logger))
  ```

- **suspicious-endpoint** (medium, +20): URL with a raw IP address instead of a hostname.

  Evidence in `package/vendor/yt_dlp/extractor/presstv.py`:

  ```text
  base_url = 'http://192.99.219.222:82/presstv'
  ```

- **binary-dropper** (medium, +20): Compiled executable or library in a package that is not declared as native.

  Evidence in `package/vendor/bin/yt-dlp.exe`:

  ```text
  package/vendor/bin/yt-dlp.exe (Windows PE)
  ```


## Suggested text for an upstream report

The npm package `dsh-yt-downloader` version `1.2.2` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- URL with a raw IP address instead of a hostname.
- Compiled executable or library in a package that is not declared as native.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fdsh-yt-downloader%401.2.2&package=npm%2Fdsh-yt-downloader%401.2.2

# Suspicious package report: `rhodawk-bounty-hunter` 2.0.3 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `rhodawk-bounty-hunter` |
| Version | `2.0.3` |
| Ecosystem | pypi |
| Risk score | 100 / 100 (high) |
| Published | 2026-11-26T09:47:55Z |
| Scanned | 2026-11-27T14:13:48Z |
| Registry page | https://pypi.org/project/rhodawk-bounty-hunter/2.0.3/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 2 files)

  Evidence in `rhodawk/tools/waf_encoder.py`:

  ```text
  ("xss-base64-script", f"<script>eval(atob('{b64}'))</script>"),

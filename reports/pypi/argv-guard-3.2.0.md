# Suspicious package report: `argv-guard` 3.2.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `argv-guard` |
| Version | `3.2.0` |
| Ecosystem | pypi |
| Risk score | 70 / 100 (high) |
| Published | 2026-12-08T00:02:03Z |
| Scanned | 2026-12-09T00:55:30Z |
| Registry page | https://pypi.org/project/argv-guard/3.2.0/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `argvguard/static/python_q3.py`:

  ```text
  # Reading a hardcoded sensitive file: open(".env").read() / Path("~/.ssh/id_rsa").read_text()
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `argvguard/dynamic/probes.py`:

  ```text
  repro_cmd=f"json.dumps(dict(os.environ)) leaks {env_key}",
  ```


## Suggested text for an upstream report

The pypi package `argv-guard` version `3.2.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code serialises the whole process environment in a file that makes network calls.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fargv-guard%403.2.0&package=pypi%2Fargv-guard%403.2.0

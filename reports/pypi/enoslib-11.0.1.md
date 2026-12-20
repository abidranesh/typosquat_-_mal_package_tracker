# Suspicious package report: `enoslib` 11.0.1 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `enoslib` |
| Version | `11.0.1` |
| Ecosystem | pypi |
| Risk score | 85 / 100 (high) |
| Published | 2026-12-18T20:58:52Z |
| Scanned | 2026-12-20T07:58:41Z |
| Registry page | https://pypi.org/project/enoslib/11.0.1/ |
| Possibly imitating | `dnslib` |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `enoslib/api.py`:

  ```text
  p.copy(src=str(priv_path), dest=f"/root/.ssh/{priv_name}", mode="600")
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `enoslib/api.py`:

  ```text
  __docker__.shell("which docker || (curl -sSL https://get.docker.com/ | sh)")
  ```

- **typosquat** (low, +6): Name is 2 edit(s) from popular package 'dnslib' (two edits apart).
- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The pypi package `enoslib` version `11.0.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Name is 2 edit(s) from popular package 'dnslib' (two edits apart).
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fenoslib%4011.0.1&package=pypi%2Fenoslib%4011.0.1

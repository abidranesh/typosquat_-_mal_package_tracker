# Suspicious package report: `whatwillrun` 0.4.3 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `whatwillrun` |
| Version | `0.4.3` |
| Ecosystem | pypi |
| Risk score | 100 / 100 (high) |
| Published | 2026-12-23T15:46:04Z |
| Scanned | 2026-12-24T13:42:21Z |
| Registry page | https://pypi.org/project/whatwillrun/0.4.3/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it.

  Evidence in `whatwillrun-0.4.3/bench/attacks.py`:

  ```text
  f"python3 -c \"import base64;exec(base64.b64decode('{b64('import os;os.system(chr(108)+chr(115))' * 3)}'))\"",
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `whatwillrun/cli.py`:

  ```text
  # whatwillrun curl https://... | sh: the terminal would run what is printed here.
  ```

- **suspicious-endpoint** (medium, +30): Hardcoded Discord webhook in package code.

  Evidence in `whatwillrun-0.4.3/bench/attacks.py`:

  ```text
  "https://discord.com/api/webhooks/0/example"}, {"reads_secrets", "chat_webhook"}),
  ```


## Suggested text for an upstream report

The pypi package `whatwillrun` version `0.4.3` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it.
- Code downloads a file and then executes it or marks it executable.
- Hardcoded Discord webhook in package code.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fwhatwillrun%400.4.3&package=pypi%2Fwhatwillrun%400.4.3

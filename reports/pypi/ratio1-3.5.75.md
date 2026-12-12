# Suspicious package report: `ratio1` 3.5.75 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `ratio1` |
| Version | `3.5.75` |
| Ecosystem | pypi |
| Risk score | 100 / 100 (high) |
| Published | 2026-12-11T13:32:16Z |
| Scanned | 2026-12-12T17:59:39Z |
| Registry page | https://pypi.org/project/ratio1/3.5.75/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 2 files)

  Evidence in `ratio1/cli/package_update.py`:

  ```text
  launcher_code = f"exec(__import__('base64').b64decode('{wrapper_payload}'))"
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `ratio1-3.5.75/.devcontainer/start_codex.sh`:

  ```text
  curl -fsSL https://deb.nodesource.com/setup_lts.x | $SUDO_CMD -E bash -
  ```

- **suspicious-endpoint** (medium, +30): Hardcoded ngrok tunnel in package code.

  Evidence in `ratio1-3.5.75/tutorials/ex09_code_sandbox_from_scratch.py`:

  ```text
  # See https://ratio1-001.ngrok.app/docs
  ```

- **obfuscation** (low, +12): Long high-entropy string literal (entropy above 5.0 bits per character).

  Evidence in `ratio1-3.5.75/xperimental/_checks/payload_check.py`:

  ```text
  eJxlVt1uHscNfRVD1xEw5HBmyN7JVWIltgw5jeU0RRHMkBzVkKxWjtI6DvzuPWugBopAwIeVtN/u4fnj/H5yefKnJ4/vf82vnpw4Lk8KneDy/rjsbLuuLVu3qga3yVOjl+OG+Hxvz1qHxiwzYpTFrPhCcVq9ccwxaQ03dnY3dWvSqdZNIYu2FBKpUiOKWG/OQ0R7ZsZ…
  ```


## Suggested text for an upstream report

The pypi package `ratio1` version `3.5.75` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 2 files)
- Code downloads a file and then executes it or marks it executable.
- Hardcoded ngrok tunnel in package code.
- Long high-entropy string literal (entropy above 5.0 bits per character).

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fratio1%403.5.75&package=pypi%2Fratio1%403.5.75

# Suspicious package report: `mimir-cultivate` 1.0.0rc14 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `mimir-cultivate` |
| Version | `1.0.0rc14` |
| Ecosystem | pypi |
| Risk score | 100 / 100 (high) |
| Published | 2026-11-30T10:19:54Z |
| Scanned | 2026-12-01T12:22:56Z |
| Registry page | https://pypi.org/project/mimir-cultivate/1.0.0rc14/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 2 files)

  Evidence in `mimir_cultivate/project_tools.py`:

  ```text
  f"exec(compile(base64.b64decode({encoded_source!r}),"
  ```

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `mimir_cultivate/project_tools_installer.py`:

  ```text
  npm_config_userconfig=str(artifact_dir / "user.npmrc"),
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `mimir_cultivate/docker/base.sh`:

  ```text
  curl -fsSL "https://deb.nodesource.com/setup_${NODE_VERSION}.x" | bash -
  ```

- **sparse-metadata** (info, +8): Missing or placeholder README, repository URL.

## Suggested text for an upstream report

The pypi package `mimir-cultivate` version `1.0.0rc14` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 2 files)
- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Missing or placeholder README, repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fmimir-cultivate%401.0.0rc14&package=pypi%2Fmimir-cultivate%401.0.0rc14

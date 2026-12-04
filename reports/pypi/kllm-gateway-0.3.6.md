# Suspicious package report: `kllm-gateway` 0.3.6 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `kllm-gateway` |
| Version | `0.3.6` |
| Ecosystem | pypi |
| Risk score | 80 / 100 (high) |
| Published | 2026-12-03T15:24:36Z |
| Scanned | 2026-12-04T17:15:33Z |
| Registry page | https://pypi.org/project/kllm-gateway/0.3.6/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 2 files)

  Evidence in `kllm_gateway-0.3.6/kernel/server_kernel.tmpl.py`:

  ```text
  exec(compile(base64.b64decode(CFG["_comfy_video_b64"]).decode(), "comfy_video.py", "exec"), mod.__dict__)
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `kllm_gateway-0.3.6/install.sh`:

  ```text
  # curl -fsSL https://raw.githubusercontent.com/SANTHAN-KUMAR/kllm/main/install.sh | sh
  ```


## Suggested text for an upstream report

The pypi package `kllm-gateway` version `0.3.6` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 2 files)
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fkllm-gateway%400.3.6&package=pypi%2Fkllm-gateway%400.3.6

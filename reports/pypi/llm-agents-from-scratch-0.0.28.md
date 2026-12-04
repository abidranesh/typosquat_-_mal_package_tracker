# Suspicious package report: `llm-agents-from-scratch` 0.0.28 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `llm-agents-from-scratch` |
| Version | `0.0.28` |
| Ecosystem | pypi |
| Risk score | 79 / 100 (high) |
| Published | 2026-12-03T07:30:40Z |
| Scanned | 2026-12-04T08:21:01Z |
| Registry page | https://pypi.org/project/llm-agents-from-scratch/0.0.28/ |

## Indicators

- **unsafe-archive** (high, +40): Archive contains absolute or parent-directory paths and was not unpacked.

  Evidence in `(archive)`:

  ```text
  unsafe: link escapes archive: 'llm_agents_from_scratch-0.0.28/docs/capstones/one/capstone_1.ipynb' -> '../../../capstones/one/capstone_1.ipynb'
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `llm_agents_from_scratch/notebook_utils/llm.py`:

  ```text
  "curl -fsSL https://ollama.com/install.sh | sh",
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The pypi package `llm-agents-from-scratch` version `0.0.28` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Archive contains absolute or parent-directory paths and was not unpacked.
- Code downloads a file and then executes it or marks it executable.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fllm-agents-from-scratch%400.0.28&package=pypi%2Fllm-agents-from-scratch%400.0.28

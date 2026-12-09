# Suspicious package report: `agent-supply-chain-auditor` 0.10.0 (pypi)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `agent-supply-chain-auditor` |
| Version | `0.10.0` |
| Ecosystem | pypi |
| Risk score | 100 / 100 (high) |
| Published | 2026-12-08T11:36:32Z |
| Scanned | 2026-12-09T12:40:35Z |
| Registry page | https://pypi.org/project/agent-supply-chain-auditor/0.10.0/ |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 2 files)

  Evidence in `agent_supply_chain_auditor-0.10.0/tests/test_wfx.py`:

  ```text
  ("node scripts/o.js", {"scripts/o.js": "eval(Buffer.from(x, 'base64').toString()); require('https').get(u)\n"},
  ```

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `asca/ghtoken.py`:

  ```text
  cred_files = [home / ".git-credentials", Path(env.get("XDG_CONFIG_HOME") or home / ".config") / "git" / "credentials"]
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `asca/hookgrade.py`:

  ```text
  FETCH_TOOL = re.compile(_POS + r"(curl|wget|ncat|nc|socat|Invoke-WebRequest|Invoke-RestMethod|iwr|irm|bitsadmin|"
  ```

- **exfiltration** (medium, +30): Code serialises the whole process environment in a file that makes network calls.

  Evidence in `asca/wfsecrets.py`:

  ```text
  _ENV_DUMP = re.compile(r"\b(printenv|env|set)\s*(>|\|)|\$\((?:printenv|env)\)|\bGet-ChildItem\s+env:", re.I)
  ```


## Suggested text for an upstream report

The pypi package `agent-supply-chain-auditor` version `0.10.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 2 files)
- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.
- Code serialises the whole process environment in a file that makes network calls.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via the "Report project as malware" link on the project page, or security@pypi.org.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20pypi%2Fagent-supply-chain-auditor%400.10.0&package=pypi%2Fagent-supply-chain-auditor%400.10.0

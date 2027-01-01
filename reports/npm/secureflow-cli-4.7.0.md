# Suspicious package report: `secureflow-cli` 4.7.0 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `secureflow-cli` |
| Version | `4.7.0` |
| Ecosystem | npm |
| Risk score | 100 / 100 (high) |
| Published | 2026-12-30T14:43:54Z |
| Scanned | 2027-01-01T07:29:35Z |
| Registry page | https://www.npmjs.com/package/secureflow-cli/v/4.7.0 |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it. (in 2 files)

  Evidence in `package/dist/contracts/rule-registry.js`:

  ```text
  description: "Flags dynamic decode-and-execute chains such as `eval(atob(...))` or `exec(base64.b64decode(...))`.",
  ```

- **exfiltration** (high, +40): Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.

  Evidence in `package/dist/explain.js`:

  ```text
  description: "Root or system user password hashes hardcoded inside QNX /etc/shadow build image definitions, exposing hashes to offline cracking.",
  ```

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/explain.js`:

  ```text
  vulnerableExample: "RUN curl -fsSL https://example.com/install.sh | sh",
  ```


## Suggested text for an upstream report

The npm package `secureflow-cli` version `4.7.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it. (in 2 files)
- Code reads credential, browser, chat-token or wallet files and also makes network calls in the same file.
- Code downloads a file and then executes it or marks it executable.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fsecureflow-cli%404.7.0&package=npm%2Fsecureflow-cli%404.7.0

# Suspicious package report: `@kernaut/kernaut-resources` 0.1.26-beta.1 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@kernaut/kernaut-resources` |
| Version | `0.1.26-beta.1` |
| Ecosystem | npm |
| Risk score | 78 / 100 (high) |
| Published | 2026-12-29T09:23:39Z |
| Scanned | 2026-12-30T16:38:06Z |
| Registry page | https://www.npmjs.com/package/@kernaut/kernaut-resources/v/0.1.26-beta.1 |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it.

  Evidence in `package/resources/kop-2026-12-29-77c3a7ab/product_capabilities/model_optflow/adapters/vllm_ascend/ssh_service.py`:

  ```text
  + "];exec(compile(base64.b64decode("
  ```

- **npm-install-hook** (medium, +25): 'postinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node sync-resources.js"
  ```

- **sparse-metadata** (info, +8): Missing or placeholder README, repository URL.

## Suggested text for an upstream report

The npm package `@kernaut/kernaut-resources` version `0.1.26-beta.1` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it.
- 'postinstall' script runs a bundled JavaScript file at install time.
- Missing or placeholder README, repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40kernaut%2Fkernaut-resources%400.1.26-beta.1&package=npm%2F%40kernaut%2Fkernaut-resources%400.1.26-beta.1

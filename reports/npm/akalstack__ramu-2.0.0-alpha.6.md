# Suspicious package report: `@akalstack/ramu` 2.0.0-alpha.6 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@akalstack/ramu` |
| Version | `2.0.0-alpha.6` |
| Ecosystem | npm |
| Risk score | 85 / 100 (high) |
| Published | 2026-12-07T17:52:46Z |
| Scanned | 2026-12-09T00:55:30Z |
| Registry page | https://www.npmjs.com/package/@akalstack/ramu/v/2.0.0-alpha.6 |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/authoring-CIZmugjE.js`:

  ```text
  installCommand: process.platform === "win32" ? "irm https://claude.ai/install.ps1 | iex" : "curl -fsSL https://claude.ai/install.sh | bash",
  ```

- **suspicious-endpoint** (medium, +30): Hardcoded ngrok tunnel in package code.

  Evidence in `package/dist/build-BBKMt-No.js`:

  ```text
  if (!/^[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?(?:\.[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?)+$/i.test(domain)) throw new Error("Enter your ngrok domain, such as example.ngrok-free.app");
  ```

- **suspicious-endpoint** (medium, +20): URL with a raw IP address instead of a hostname.

  Evidence in `package/dist/main-Be2kubCw.js`:

  ```text
  description: "Its address, such as https://host.example or http://100.64.0.2:7788"
  ```


## Suggested text for an upstream report

The npm package `@akalstack/ramu` version `2.0.0-alpha.6` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- Hardcoded ngrok tunnel in package code.
- URL with a raw IP address instead of a hostname.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40akalstack%2Framu%402.0.0-alpha.6&package=npm%2F%40akalstack%2Framu%402.0.0-alpha.6

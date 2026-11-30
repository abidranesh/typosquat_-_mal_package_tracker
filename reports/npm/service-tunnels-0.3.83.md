# Suspicious package report: `service-tunnels` 0.3.83 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `service-tunnels` |
| Version | `0.3.83` |
| Ecosystem | npm |
| Risk score | 85 / 100 (high) |
| Published | 2026-11-29T08:47:09Z |
| Scanned | 2026-11-30T23:45:02Z |
| Registry page | https://www.npmjs.com/package/service-tunnels/v/0.3.83 |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/dist/tools.js`:

  ```text
  const res = await fetch("https://aka.ms/vs/17/release/vc_redist.x64.exe", { redirect: "follow" });
  ```

- **suspicious-endpoint** (medium, +30): Hardcoded ngrok tunnel in package code.

  Evidence in `package/dist/gateway.d.ts`:

  ```text
  /** Public host (e.g. demo.ngrok-free.app). */
  ```

- **suspicious-endpoint** (medium, +20): URL with a raw IP address instead of a hostname.

  Evidence in `package/dist/proxy.js`:

  ```text
  // A Host header for the default port (`http://1.2.3.4/`) carries no port — the
  ```


## Suggested text for an upstream report

The npm package `service-tunnels` version `0.3.83` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- Hardcoded ngrok tunnel in package code.
- URL with a raw IP address instead of a hostname.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fservice-tunnels%400.3.83&package=npm%2Fservice-tunnels%400.3.83

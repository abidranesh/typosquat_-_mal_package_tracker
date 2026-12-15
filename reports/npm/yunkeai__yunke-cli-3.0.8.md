# Suspicious package report: `@yunkeai/yunke-cli` 3.0.8 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `@yunkeai/yunke-cli` |
| Version | `3.0.8` |
| Ecosystem | npm |
| Risk score | 74 / 100 (high) |
| Published | 2026-12-14T02:10:58Z |
| Scanned | 2026-12-15T08:34:38Z |
| Registry page | https://www.npmjs.com/package/@yunkeai/yunke-cli/v/3.0.8 |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it.

  Evidence in `package/dist/bundle.js`:

  ```text
  const _0x3b3aac=_0x3af6;(function(_0x334682,_0x5ef57b){const _0x1bae20=_0x3af6,_0x3725c4=_0x334682();while(!![]){try{const _0x3672e7=-parseInt(_0x1bae20(0xb3f))/0x1+-parseInt(_0x1bae20(0xa95))/0x2*(p…
  ```

- **npm-install-hook** (medium, +25): 'postinstall' script runs a bundled JavaScript file at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "node scripts/postinstall.cjs"
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The npm package `@yunkeai/yunke-cli` version `3.0.8` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it.
- 'postinstall' script runs a bundled JavaScript file at install time.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2F%40yunkeai%2Fyunke-cli%403.0.8&package=npm%2F%40yunkeai%2Fyunke-cli%403.0.8

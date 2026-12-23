# Suspicious package report: `easy-devops` 1.4.20 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `easy-devops` |
| Version | `1.4.20` |
| Ecosystem | npm |
| Risk score | 77 / 100 (high) |
| Published | 2026-12-22T18:12:00Z |
| Scanned | 2026-12-23T23:52:25Z |
| Registry page | https://www.npmjs.com/package/easy-devops/v/1.4.20 |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/src/lib/installer/winget-install.ps1`:

  ```text
  Invoke-WebRequest -Uri $VCppRedistributable_Url -OutFile $VCppRedistributable_Path
  ```

- **suspicious-endpoint** (medium, +30): Hardcoded Discord webhook in package code.

  Evidence in `package/dist/ui/assets/socket-ClYJVkwP.js`:

  ```text
  import"./index-Bpl0U1Q2.js";const D=new Set;function q(e){return D.add(e),()=>{D.delete(e)}}const l=e=>new Date(Date.now()+e*864e5).toISOString(),K=()=>({nginx_down:{enabled:!0,channelIds:[]},cert_ex…
  ```

- **obfuscation** (low, +12): Long high-entropy string literal (entropy above 5.0 bits per character).

  Evidence in `package/src/core/deploy/deployKey.js`:

  ```text
  AAAAB3NzaC1yc2EAAAADAQABAAABgQCj7ndNxQowgcQnjshcLrqPEiiphnt+VTTvDP6mHBL9j1aNUkY4Ue1gvwnGLVlOhGeYrnZaMgRK6+PKCUXaDbC7qtbW8gIkhL7aGCsOr/C56SJMy/BCZfxd1nWzAOxSDPgVsmerOBYfNqltV9/hWCqBywINIR+5dIg6JTJ72pc…
  ```


## Suggested text for an upstream report

The npm package `easy-devops` version `1.4.20` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- Hardcoded Discord webhook in package code.
- Long high-entropy string literal (entropy above 5.0 bits per character).

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Feasy-devops%401.4.20&package=npm%2Feasy-devops%401.4.20

# Suspicious package report: `smoonb` 1.1.2 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `smoonb` |
| Version | `1.1.2` |
| Ecosystem | npm |
| Risk score | 80 / 100 (high) |
| Published | 2026-12-15T20:06:42Z |
| Scanned | 2026-12-17T02:53:21Z |
| Registry page | https://www.npmjs.com/package/smoonb/v/1.1.2 |

## Indicators

- **npm-install-hook** (high, +40): 'preinstall' script runs a shell, downloader or inline code at install time.

  Evidence in `package.json`:

  ```text
  "preinstall": "node -e "if(process.env.npm_config_global) { console.error('\n❌ SMOONB NÃO DEVE SER INSTALADO GLOBALMENTE!\n\n📋 Para usar o smoonb, instale localmente no seu projeto:\n npm install smo…
  ```

- **npm-install-hook** (high, +40): 'postinstall' script runs a shell, downloader or inline code at install time.

  Evidence in `package.json`:

  ```text
  "postinstall": "echo '\n✅ smoonb instalado com sucesso!\n💡 Execute: npx smoonb backup\n📖 Documentação: https://github.com/almmello/smoonb\n'"
  ```


## Suggested text for an upstream report

The npm package `smoonb` version `1.1.2` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- 'preinstall' script runs a shell, downloader or inline code at install time.
- 'postinstall' script runs a shell, downloader or inline code at install time.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fsmoonb%401.1.2&package=npm%2Fsmoonb%401.1.2

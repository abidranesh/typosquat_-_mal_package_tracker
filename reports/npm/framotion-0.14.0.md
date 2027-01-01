# Suspicious package report: `framotion` 0.14.0 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `framotion` |
| Version | `0.14.0` |
| Ecosystem | npm |
| Risk score | 87 / 100 (high) |
| Published | 2026-12-30T14:21:55Z |
| Scanned | 2027-01-01T07:29:35Z |
| Registry page | https://www.npmjs.com/package/framotion/v/0.14.0 |
| Possibly imitating | `remotion` |

## Indicators

- **binary-dropper** (medium, +35): Code downloads a file and then executes it or marks it executable.

  Evidence in `package/bin/framotion.js`:

  ```text
  const answer = await fetch(films.url).catch((e) => stop(`the films could not be downloaded: ${e.message}. Try again`));
  ```

- **new-publisher-similar-name** (medium, +20): Recently created package from a publisher with little history, with a name similar to popular package 'remotion'.
- **binary-dropper** (medium, +20): Compiled executable or library in a package that is not declared as native.

  Evidence in `package/programs/framotion-linux-arm64`:

  ```text
  package/programs/framotion-linux-arm64 (ELF), package/programs/framotion-linux-x64 (ELF), package/programs/framotion-macos-apple (Mach-O) and 2 more
  ```

- **typosquat** (low, +12): Name is 2 edit(s) from popular package 'remotion' (two edits apart).

## Suggested text for an upstream report

The npm package `framotion` version `0.14.0` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code downloads a file and then executes it or marks it executable.
- Recently created package from a publisher with little history, with a name similar to popular package 'remotion'.
- Compiled executable or library in a package that is not declared as native.
- Name is 2 edit(s) from popular package 'remotion' (two edits apart).

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fframotion%400.14.0&package=npm%2Fframotion%400.14.0

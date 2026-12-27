# Suspicious package report: `pj-map-core` 1.0.40 (npm)

> Generated automatically by PkgWatch from static analysis. The package was **not** installed or executed. This is a lead for human review, not a verdict: false positives happen.

| | |
|---|---|
| Package | `pj-map-core` |
| Version | `1.0.40` |
| Ecosystem | npm |
| Risk score | 89 / 100 (high) |
| Published | 2026-12-25T08:32:35Z |
| Scanned | 2026-12-27T06:17:41Z |
| Registry page | https://www.npmjs.com/package/pj-map-core/v/1.0.40 |

## Indicators

- **obfuscation** (high, +45): Code decodes or unpacks a hidden payload and executes it.

  Evidence in `package/public/vusd_sdk_core/sdk/lib/cesiumjs/mars3d/mars3d.js`:

  ```text
  var _0x96c9=['X2Vycm9yRXZlbnQ=','ZmEgZmEtc2VuZC1v','b25TZXRaSW5kZXg=','ZGVwdGhCaWFz','X2RyYXdHcmlk','YWpheA==','X3dpZHRo','aW5zdGFuY2Vz','dmFsdWU=','aGFuZGxlcl9vbkxlZnRVcA==','X2dldFdpbldpZEhlaQ==','…
  ```

- **obfuscation** (medium, +20): Strings are assembled from long character-code chains.

  Evidence in `package/public/vusd_sdk_core/sdk/lib/cesiumjs/plugins/navigation/mars3d-navigation.js`:

  ```text
  !function(e,t){"object"==typeof exports&&"object"==typeof module?module.exports=t(require("cesium/Cesium")):"function"==typeof define&&define.amd?define(["cesium/Cesium"],t):"object"==typeof exports?…
  ```

- **suspicious-endpoint** (medium, +20): URL with a raw IP address instead of a hostname.

  Evidence in `package/public/vusd_sdk_core/sdk/lib/config/marsUrl.js`:

  ```text
  url:"http://168.4.0.3:8842/OGC/rest/jd2000/",
  ```

- **sparse-metadata** (info, +4): Missing or placeholder repository URL.

## Suggested text for an upstream report

The npm package `pj-map-core` version `1.0.40` shows indicators consistent with a supply-chain attack. Static analysis (no execution) found:

- Code decodes or unpacks a hidden payload and executes it.
- Strings are assembled from long character-code chains.
- URL with a raw IP address instead of a hostname.
- Missing or placeholder repository URL.

Please review the package and remove it if it violates registry policy.

## Before forwarding

1. Open the registry page and read the flagged files yourself.
2. Confirm the behaviour is not a legitimate feature of the package.
3. If it holds up, report it via https://www.npmjs.com/support (choose "Report malware"), or the "Report malware" link on the package page.
4. If it does not, record it here: https://github.com/abidranesh/typosquat_-_mal_package_tracker/issues/new?template=false-positive.yml&labels=false-positive&title=False%20positive%3A%20npm%2Fpj-map-core%401.0.40&package=npm%2Fpj-map-core%401.0.40

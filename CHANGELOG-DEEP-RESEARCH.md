# Changelog (Deep Research standalone build)

This file records the local modifications made to the cloned `anomalyco/browse` v0.0.16 source for a standalone Deep Research relay.

## [0.0.16-dr] - 2026-12-06

### Changed
- Cloned source: `https://github.com/anomalyco/browse.git` (tag `v0.0.16`, shallow clone) into `C:\Users\Admin\browse-deep-research-src`.
- Renamed environment variable prefix in source (97 files): `OPENCODE_BROWSER_*` -> `DEEP_RESEARCH_BROWSER_*` (includes `DEEP_RESEARCH_BROWSER_HOME`, `DEEP_RESEARCH_BROWSER_PORT`, `DEEP_RESEARCH_BROWSER_EXTENSION_ORIGINS`).
- Built CLI bundle from modified source: `C:\Users\Admin\browse-deep-research-src\cli\dist\cli.mjs` (version `0.0.16-dr`).
- Built Windows exe from modified bundle: `C:\Users\Admin\browse-deep-research-src\cli\dist\browse-deep-research.exe` (version reports `0.0.16-dr`).

### Operational setup (local)
- Standalone relay run on isolated port/home (no shared relay/state with other browse relay):
  - `DEEP_RESEARCH_BROWSER_HOME=C:\Users\Admin\.local\share\deep-research-browse`
  - `DEEP_RESEARCH_BROWSER_PORT=19999`
  - Relay URL: `http://127.0.0.1:19999`

### Notes
- This is a local modified build, not an official upstream release.
- The Windows exe is not byte-identical to the original installed `browse.exe`.
- Original installed binary (measured): `C:\Users\Admin\.local\bin\browse.exe`, v0.0.16, 140,987,392 bytes, SHA256 `CEFC7FE82829133F8806341BF2587D1C081F093C43671DEDD60F752847BEC1B1`.
- Modified exe (measured): `C:\Users\Admin\browse-deep-research-src\cli\dist\browse-deep-research.exe`, 107,406,848 bytes, version `0.0.16-dr`.

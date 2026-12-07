# Changelog — OdxPrism ODX UDS Viewer

## [1.0.0] — 2026-12-07
- **Initial Release (`PODXPRISM`):**
  - Native offline `ASAM ODX 2.2.0` (`.odx`, `.odx-*`) and compressed `.pdx` ZIP archive explorer showing `DIAG-LAYER`, `DIAG-SERVICE`, `DOP`, `COMPU-METHOD` (`LINEAR` / `TEXTTABLE`), and 3-byte `DTC` fault tables.
  - `[Pro]` Offline `ISO 14229 UDS` hex payload decoder supporting ODX-matched requests/positive responses, `0x7F` Negative Response Codes (`NRC`), and `0x59 02` DTC status availability masks + 1-click sample hex synthesizer.
  - `[Pro]` ODX `ID-REF`, duplicate `ID`, parameter byte/bit overlap, and `COMPU-METHOD` validator.
  - `[Pro]` Semantic ODX/PDX revision diff (`Alt+Shift+B` & native `Ctrl+D`), clean-room `C99 (.h)` / `Python (.py)` UDS codegen, and deterministic `HmacSHA256` OEM NDA scrubber (`Alt+Shift+R`) remapping `ID`/`ID-REF`, `SHORT-NAME`, `LONG-NAME`, and `TEXT` while preserving wire layouts.

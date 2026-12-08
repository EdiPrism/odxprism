# OdxPrism ODX UDS Viewer — Offline ASAM ODX 2.2.0, PDX & ISO 14229 UDS Workbench for JetBrains IDEs

[![JetBrains Marketplace](https://img.shields.io/badge/JetBrains_Marketplace-OdxPrism_%2337168-087CFA)](https://plugins.jetbrains.com/plugin/37168-odxprism-odx-uds-viewer)
[![Portal](https://img.shields.io/badge/Docs_%26_Reference-ediprism.github.io%2Fodx%2F-D97706)](https://ediprism.github.io/odx/)
[![Execution](https://img.shields.io/badge/Execution-100%25_Offline_%26_Air--Gapped-10B981)](https://ediprism.github.io/privacy.html)
[![Platform](https://img.shields.io/badge/JetBrains_IDEs-2025.1%2B_(CLion_%2F_PyCharm_%2F_IDEA_%2F_Rider)-087CFA)](https://plugins.jetbrains.com/plugin/37168-odxprism-odx-uds-viewer)

**Deterministic, 100% offline / air-gapped automotive ECU diagnostics workbench for `ASAM ODX 2.2.0 / ISO 22901-1` (`.odx`, `.odx-d`, `.odx-c`, `.odx-cs`, `.odx-e`, `.odx-f`, `.odx-fd`, `.odx-m`, `.odx-v`), compressed `PDX` ZIP containers (`.pdx`), and `ISO 14229 UDS` hex payloads featuring `DIAG-SERVICE` / `DOP` / `COMPU-METHOD` / `DTC` exploration, offline UDS hex request/response/`0x7F NRC`/`0x59 DTC` decoding, dangling `ID-REF` & byte-overlap validation, semantic `Ctrl+D` revision diff, clean-room `C99` & `Python` UDS codegen, and deterministic `HmacSHA256` OEM NDA scrubbing across all JetBrains IDEs.**

![OdxPrism Live IDE Walkthrough](./assets/odxprism-showcase.gif)

---

## Live JetBrains IDE Captures

| Feature | Live Capture |
| :--- | :--- |
| **ASAM ODX / PDX Services, DOP Parameters & DTCs** | ![Services & Parameters](./assets/01-odx-services-params-and-dtcs.png) |
| **Offline Dangling `ID-REF` & Bit-Overlap Validator** | ![ODX Validator](./assets/02-odx-idref-and-bit-overlap-validator.png) |
| **Offline `ISO 14229 UDS` Hex / `0x7F NRC` / `0x59 DTC` Decoder** | ![UDS Hex Decoder](./assets/03-uds-hex-nrc-and-dtc-decoder.png) |
| **Semantic ODX Revision Diff (`Ctrl+D`)** | ![Semantic ODX Diff](./assets/04-semantic-odx-revision-diff-ctrl-d.png) |
| **Offline `C99 (.h)` & `Python (.py)` UDS Codegen** | ![C99 / Python UDS Codegen](./assets/05-c99-python-uds-codegen.png) |
| **Deterministic `HmacSHA256` OEM NDA Scrubber (`Alt+Shift+R`)** | ![OEM NDA Scrubber](./assets/06-oem-nda-scrubber.png) |

---

## Free Tier vs. `[Pro]` Feature Matrix

| Capability | Free Tier | `[Pro]` Tier (14-Day Free Trial) |
| :--- | :---: | :---: |
| **Dedicated `.odx` / `.odx-*` & Native Compressed `.pdx` ZIP Archive Explorer** | Yes | Yes |
| **`DIAG-SERVICE`, `DOP`, `COMPU-METHOD` (`LINEAR` / `TEXTTABLE`) & 3-Byte `DTC` (`P`/`C`/`B`/`U`) Catalog** | Yes | Yes |
| **Fast XML Syntax Highlighting & Click-to-Line Navigation + Zero Startup Nag Modals** | Yes | Yes |
| **Offline `ISO 14229 UDS` Hex Request, Positive Response, `0x7F NRC` & `0x59` DTC Status Mask Decoder** | — | **Yes** |
| **ODX Dangling `ID-REF`, Duplicate `ID` & Parameter Byte/Bit-Overlap Validator** | — | **Yes** |
| **Semantic ODX / PDX Revision Diff (`Alt+Shift+B` & Native `Ctrl+D`)** | — | **Yes** |
| **1-Click Clean-Room `C99 (.h)` & `Python (.py)` UDS Codegen, CSV Export & OEM NDA Scrubber (`Alt+Shift+R`)** | — | **Yes** |

---

## Legal, Privacy & Support

- **Privacy & Air-Gapped Security Attestation:** [PRIVACY.md](./PRIVACY.md) • [ediprism.github.io/privacy.html](https://ediprism.github.io/privacy.html)
- **End-User License Agreement (EULA):** [EULA.md](./EULA.md) • [ediprism.github.io/eula.html](https://ediprism.github.io/eula.html)
- **Release Notes:** [CHANGELOG.md](./CHANGELOG.md)
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/EdiPrism/odxprism/issues)

*ODX is a standard of ASAM e.V. and ISO 22901-1. UDS is standardized under ISO 14229. OdxPrism is an independent clean-room developer tool by EdiPrism and is not affiliated with, endorsed by, or sponsored by ASAM e.V., ISO, Vector Informatik GmbH, or JetBrains s.r.o.*

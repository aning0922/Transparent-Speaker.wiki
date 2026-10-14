# Transparent Speaker Wiki

[简体中文](https://github.com/aning0922/Transparent-Speaker/wiki/Home) · [English](https://github.com/aning0922/Transparent-Speaker/wiki/Home_EN) · [GitHub](https://github.com/aning0922/Transparent-Speaker) · [Releases](https://github.com/aning0922/Transparent-Speaker/releases)

![V26 assembly](https://raw.githubusercontent.com/aning0922/Transparent-Speaker/v0.1.0-alpha.1/docs/assets/hero-v26.png)

This is the practical guide to running, understanding, building and maintaining the project. You can start with the desktop demo without buying hardware. The mechanical design remains **V26 manufacturing candidate 02**: physical trials and whole-machine acceptance are pending.

## Choose a path

- **Try the software**：[Software quick start](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Quickstart_EN) → [Configuration reference](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration_EN) → [Troubleshooting](https://github.com/aning0922/Transparent-Speaker/wiki/Troubleshooting_EN)
- **Understand or build the prototype**：[Hardware overview](https://github.com/aning0922/Transparent-Speaker/wiki/Hardware-Overview_EN) → [Parts catalog](https://github.com/aning0922/Transparent-Speaker/wiki/Parts-Catalog_EN) → [Wiring and BOM](https://github.com/aning0922/Transparent-Speaker/wiki/Wiring-and-BOM_EN) → [Manufacturing and trials](https://github.com/aning0922/Transparent-Speaker/wiki/Manufacturing_EN) → [Assembly and validation](https://github.com/aning0922/Transparent-Speaker/wiki/Assembly-and-Validation_EN) → [Validation worksheet](https://github.com/aning0922/Transparent-Speaker/wiki/Validation-Worksheet_EN)
- **Extend the application**：[Software architecture](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Architecture_EN) → [API reference](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference_EN) → [Device deployment](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment_EN)
- **Maintain a release**：[Publishing and maintenance](https://github.com/aning0922/Transparent-Speaker/wiki/Publishing_EN)

## Complete handbook

| Page | Contents |
| --- | --- |
| [Software quick start](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Quickstart_EN) | First run, display/controller, lyrics and tests |
| [Configuration reference](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration_EN) | CLI, config files, defaults and local overrides |
| [Software architecture](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Architecture_EN) | State ownership, commands, events and source arbitration |
| [API reference](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference_EN) | HTTP, WebSocket, pairing and error handling |
| [Device deployment](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment_EN) | Linux, services, hardware profiles, sources and staged checks |
| [Troubleshooting](https://github.com/aning0922/Transparent-Speaker/wiki/Troubleshooting_EN) | Installation, UI, pairing, lyrics, sources and hardware |
| [Hardware overview](https://github.com/aning0922/Transparent-Speaker/wiki/Hardware-Overview_EN) | System components, version relationships and geometry limits |
| [Parts catalog](https://github.com/aning0922/Transparent-Speaker/wiki/Parts-Catalog_EN) | Codes, revision selection, V26 changes and model downloads |
| [Wiring and BOM](https://github.com/aning0922/Transparent-Speaker/wiki/Wiring-and-BOM_EN) | Power branches, GPIO, UART, USB and fastener quantities |
| [Manufacturing and trials](https://github.com/aning0922/Transparent-Speaker/wiki/Manufacturing_EN) | File selection, T01/T02/T03, slicing and CAD rebuild |
| [Assembly and validation](https://github.com/aning0922/Transparent-Speaker/wiki/Assembly-and-Validation_EN) | Assembly stages, checkpoints and stop conditions |
| [Validation worksheet](https://github.com/aning0922/Transparent-Speaker/wiki/Validation-Worksheet_EN) | Copyable forms for coupons, fit and system validation |
| [Publishing and maintenance](https://github.com/aning0922/Transparent-Speaker/wiki/Publishing_EN) | Repository, Wiki, releases, inventories and maintenance |

## Version and evidence

The first public software/design snapshot is **v0.1.0-alpha.1**. V25 is the source geometry baseline; V26 changes 19 printed parts without adding hardware SKUs. Software tests, nominal CAD checks and physical results are tracked separately. Old P04 plates are withdrawn.

See [release validation](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/release/VALIDATION.md), [source provenance](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/release/PROVENANCE.md), [visual provenance](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/release/visuals.json), [license](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/LICENSE) and [third-party notices](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/THIRD_PARTY_NOTICES.md). The images are CAD renders with approximate materials, not photographs or manufacturing acceptance evidence.

The versioned source of every Wiki page is in the repository’s `wiki/` directory. Update both languages and regenerate the hosted Wiki using [Publishing](https://github.com/aning0922/Transparent-Speaker/wiki/Publishing_EN).

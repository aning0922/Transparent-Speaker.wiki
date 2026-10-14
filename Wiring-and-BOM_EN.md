# Wiring and BOM

[中文](https://github.com/aning0922/Transparent-Speaker/wiki/Wiring-and-BOM) · [Hardware Overview](https://github.com/aning0922/Transparent-Speaker/wiki/Hardware-Overview_EN) · [Assembly and Validation](https://github.com/aning0922/Transparent-Speaker/wiki/Assembly-and-Validation_EN)

This is a public configuration reference, not a released whole-machine wiring procedure. While unpowered, verify board revision, connector orientation, current rating, insulation, fuse, and strain relief. Do not infer any unlisted pin/end-point from photos or neighboring pins.

## Core components and BOM boundary

| Subsystem | Current public reference | Quantity / boundary |
| --- | --- | --- |
| Controller | KICKPI K11C V1.2 / RK3566 | 1; requires matching device image, kernel, and display |
| Display | LG LP156WFC-SPN1 bare panel, native eDP | 1; COF/eDP must not be clamped or sharply bent |
| Amplifier/drivers | FLOG TAS5805 USB/Bluetooth DSP; B3N | 1 amplifier, one left and one right driver; USB input is primary |
| Encoder | Round EC11 module + 3.3 V LDO | One each; use this LDO arrangement, not a module silkscreen as supply proof |
| Lighting | DFRobot DRI0050, 12 V constant-voltage strip and optics | One set; temperature, PWM, and optics await whole-machine validation |
| External input | 12 V / 10 A design specification, 5.5/2.5 mm DC, center-positive | Real continuous rating, fuse coordination, and installation remain unverified |

[Fastener-count CSV](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/hardware/fasteners-v26.csv) gives model counts: 124 inserts and 153 screws. It is not a purchase-package list and excludes adhesive, wire, washers, and unbound items. Insert dimension-field order follows project data and must not be inferred from its name. V26 has only S04 −2 / S05 +2 as hardware delta, with no new purchase SKU.

## Confirmed signal connections

| Function | K11C end | Peripheral end / constraint |
| --- | --- | --- |
| FLOG USB | J2502-2 D−, -3 D+, -4 GND | FLOG rear pads; J2502-1 VBUS is open and insulated; FLOG receives separate 12 V |
| Dimming UART7 | J9100-17 TX, -15 RX, -13 GND | DRI J4-2 RX, J4-1 TX, J4-3 GND; J4-4 VCC is **not connected**; DRI has separate 12 V |
| Encoder A / B / KEY | J9100-5 GPIO3_D2, -7 GPIO3_D3, -9 GPIO3_D4 | chip3 lines 26/27/28; retain a 1 kΩ series resistor on each reference harness line |
| Encoder common ground | J9100-6 GND | Return separately from LDO input-ground branch to board end |
| LDO input/output | J9100-2 5 V, -3 GND → LDO VIN/GND | LDO OUT 3.3 V connects **only to encoder supply** |
| LCD | Native eDP connector and matching panel cable | Retain full harness, natural bend, and strain relief |

UART software reference is `/dev/ttyS7`, 9600 8N1, Modbus address 50 in [hardware_k11c.json](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/software/config/hardware_k11c.json). Verify GPIO line numbers/device nodes against the actual kernel. The LDO design has slow-turn/press and one shutdown-steady-state record, but high-speed, transient, and long-term behavior are unverified. Do not substitute always-on 3.3 V or confuse UART TX/RX/GND with encoder GPIO/LDO supply.

## Power, return, and shutdown boundary

The design path is external 12 V → F0 → PA; relay NO makes PS; PS feeds board/display through F1, amplifier through F2, and lighting through F3; PA feeds always-on power control through F4; negative returns to PG. Design starting values are F0 T8 A, F1 T5 A, F2 T3 A, F3 T1.25 A, and F4 T0.5 A. Inrush, series choice, DC rating, and protection coordination are not qualified.

Amplifier L+/L− connects only to the left driver and R+/R− only to the right. **L− and R− are not common ground: do not join them or connect either to PG.** USB ground is not a substitute for the independent power return. The board's back-soldered 12 V entry remains a design proposal; finished insulation and connection need physical validation. Do not use two board power feeds simultaneously.

Final cut power GPIO3_D5 / J9100-11 is reserved for the kernel's late shutdown phase and must not be driven directly from userspace. QF cannot determine that Linux has shut down safely. Do not enable automatic main-power cut until a full-machine test passes; record power-on, abnormal shutdown, and temperature rise in [Assembly and Validation](https://github.com/aning0922/Transparent-Speaker/wiki/Assembly-and-Validation_EN).

# BOM & signal-level plan (ESP32 3.3 V ↔ receiver)

Per-line level treatment for the in-chassis build. Rule of thumb: ESP32 GPIOs are **not 5 V tolerant** (abs max ≈ 3.6 V), so every 5 V-domain input needs a divider or a shifter; every ESP→5 V-domain output needs open-drain + pull-up, a transistor, or a HCT-input buffer.

## Level treatment per interface

| Interface | Direction | Receiver-side level | Treatment | Notes |
|---|---|---|---|---|
| RI jack (data) | ESP → AVR | TTL, 5 V idle | **BSS138 shifter channel** (LV 3.3 V, HV pull-up to 5 V standby) — open-drain matches RI's wired-AND nature. Quick-test alternative: 3.3 V push-pull through 1 kΩ (ESP8266 RI projects prove 3.3 V works on real units). | 1 channel |
| Master-volume encoder A/B | **bidirectional** (inject + read manual turns) | 5 V pull-ups; encoder shorts to GND | **BSS138 shifter, 2 channels** — open-drain injection mimics the encoder exactly; ESP reads manual turns through the same channels | 2 channels |
| IR receiver output line | AVR → ESP | ~5 V logic | **Divider** (10 kΩ series + 20 kΩ to GND ≈ 3.3 V) | 1 line |
| PSU main rail / POFF | AVR → ESP | 5–12 V | **Divider** sized to the measured rail | 1 line |
| Front-panel key ladder | AVR → ESP (read only) | ladder top ~5 V | **High-impedance dividers** (100 k + 47 k) into ADC — don't load the ladder | 3–4 lines |
| VFD display lines | AVR → ESP (sniff) | **unknown until capture** — serial-to-driver lines are ~5 V TTL; direct grid/anode drive is +30–60 V | Logic-analyser capture first (proper probes), then per-line dividers/comparators; never wire ESP to high-voltage lines directly | decided post-capture |
| S/PDIF out | ESP → AVR | needs ≥ TTL into 5 V domain | **74AHCT1G04** (TTL-threshold input, 5 V supply) → S/PDIF network. Plain 74HC04 at 5 V is marginal (V_IH 3.5 V vs our 3.3 V) — use **AHCT/HCT**, not HC | 1 gate |
| 5 V standby tap | power | 5 V | Devkit 5 V/VIN pin (onboard regulator), **polyfuse + bulk cap at the tap** | — |

**"2-way boosters" verdict:** yes, but only two lines truly need them — RI and the volume encoder — and a BSS138 4-channel bidirectional board (the €2–3 "logic level converter") covers both plus the IR and power-rail inputs. Everything one-way gets a divider; S/PDIF gets the HCT gate.

## Shopping list — FINAL consolidated BOM (2026-12-15) — **Variant A: CHOSEN**

Everything needed for the full build, including the SN74AHCT125N already on Sander's desk. Variant B (below) is archived as the no-AHCT125 alternative.

### A. Core

| Part | Qty | Purpose | ~€ | Have |
|---|---|---|---|---|
| ESP32-WROVER-**IE** devkit (PSRAM, IPEX antenna) | 1 | SendSpin player, all control, sniffing | 10–15 | ☐ |

### B. Active — level handling

| Part | Qty | Purpose | ~€ | Have |
|---|---|---|---|---|
| **SN74AHCT125N** (quad buffer, DIP-14) | 1 | Gate 1: S/PDIF buffer (3.3 V→5 V CMOS); Gate 2: RI driver at true 5 V (1 kΩ series — limits contention when the receiver relays RI traffic); gates 3–4 spare. OE pins → GND. DIP-14 socket recommended | — | ✓ on desk |
| BSS138 4-ch bidirectional shifter board | 1 | Encoder A/B **inject + read** (2 channels used); HV side referenced to 5 V standby | 2 | ☐ |

### C. Passives (signal conditioning)

| Part | Qty | Purpose |
|---|---|---|
| Resistor kit: 1 k, 10 k, 20 k, 47 k, 100 k, 75 Ω | 1 kit | S/PDIF 75 Ω; RI 1 kΩ series; IR divider (10 k+20 k); rail divider (100 k+33 k, final value after measuring the rail); key-ladder dividers ×3 (100 k+47 k); VFD line dividers ×3 (10 k+20 k, final after capture) |
| Coupling cap 0.1 µF (film/ceramic) | 1 | S/PDIF DC block |
| 0.1 µF ceramics | 3 | decoupling (AHCT125 VCC, ESP 3.3 V, tap) |

### D. Power conditioning (standby tap)

| Part | Qty | Purpose |
|---|---|---|
| PTC polyfuse 500–750 mA | 1 | in series with the tap |
| Electrolytic 470–1000 µF / 16 V | 1 | bulk at the tap (Wi-Fi TX peaks) |

### E. Antenna & mounting

| Part | Qty | Purpose | ~€ |
|---|---|---|---|
| IPEX/u.FL → external antenna pigtail | 1 | 2.4 GHz out of the metal chassis | 2–4 |
| Perma-proto board + header strips | 1 | mount devkit, AHCT125, shifter, passives | 2–3 |
| Silicone hookup wire 26–30 AWG + heatshrink | 1 set | internal wiring | 3 |
| Standoffs / foam tape | 1 | chassis mounting, away from transformer/heatsink | 1 |
| USB cable (µ-B, existing drawer cable — no purchase) | 1 | first flash; ESPHome OTA afterwards | 0 |
| 3.5 mm mono plug + RCA plug (optional) | 1 ea | bench testing RI/coax without soldering direct | 1 |

### F. Tools (one-time)

| Tool | Purpose | ~€ |
|---|---|---|
| Logic analyser 8-ch ≥ 24 MHz (sigrok clone) + probes | **required**: VFD `FL-DIN/CLK/STB` capture + segment-map differencing session. Inputs rated 0–5 V → clip probes directly onto the three display lines for the capture (no dividers needed for capture; dividers are for the permanent ESP taps). Runs with free sigrok/PulseView (fx2lafw driver). | 8–12 |
| Multimeter | rail measurement, divider sizing, verification | (owned) |

Analyser purchase options (sigrok/PulseView-compatible fx2 clones):

- **Tinytronics LOGIC8, €9.75**: <https://www.tinytronics.nl/en/tools-and-mounting/measuring/oscilloscopes-and-logic-analyzers/logic-analyzer-8-channel-usb> (8ch/24 MHz, Saleae/sigrok/PulseView-compatible, incl. jumpers; SKU 000319, Eindhoven warehouse — AZ-Delivery DE/UK closed as of 2026-12)
- BerryBase (SparkFun TOL-18627, €29.90): <https://www.berrybase.de/en/sparkfun-usb-logic-analyser-24mhz-8-channels>

### G. Software (free)

MA add-on ≥ 2.11.0b4 (beta channel), ESPHome ≥ 2026.3, Home Assistant.

**Total spend: ≈ €35–45** including the logic analyser (AHCT125 excluded — already owned).

## Shopping list — Variant B (original plan, without the SN74AHCT125N)

Functionally identical; the two BSS138 boards take over RI, encoder, IR and rail, and a single 74AHCT1G04 gate covers S/PDIF.

| Part | Qty | Purpose | ~€ |
|---|---|---|---|
| ESP32-WROVER-**IE** devkit (PSRAM, IPEX antenna) | 1 | player + control | 10–15 |
| BSS138 4-ch bidirectional shifter board | **2** | RI drive, encoder A/B inject+read, IR in, rail in | 4 |
| 74AHCT1G04 single gate (DIP/SOT) | 2 (1 spare) | S/PDIF buffer, TTL-input at 5 V | 1 |
| S/PDIF network: 75 Ω ×2, 0.1 µF coupling cap, optional pulse transformer | 1 set | coax output spec-compliance | 2–5 |
| Resistor kit (10 k/20 k/47 k/100 k/1 k) | 1 | dividers, pull-ups, series protection | 3 |
| PTC polyfuse 500–750 mA | 1 | standby-tap protection | 0.5 |
| Electrolytic 470–1000 µF / 16 V + 0.1 µF ceramics | 1 + few | bulk/local decoupling at tap | 1.5 |
| 2N2222 + base resistors | 2 | alternative RI driver (open-collector) | 0.5 |
| IPEX/u.FL → antenna pigtail | 1 | 2.4 GHz out of the metal chassis | 2–4 |
| Perma-proto/protoboard + header strips | 1 | mount everything | 2–3 |
| Silicone hookup wire 26–30 AWG, heatshrink | 1 set | internal wiring | 3 |
| USB cable (existing drawer cable — no purchase) | 1 | first flash, then OTA | 0 |
| Logic analyser 8-ch ≥ 24 MHz + probes | 1 | VFD capture — required | 8–12 |

Total ≈ **€40–50** including the analyser.

**Variant choice:** pure parts-on-hand economics. Variant A (AHCT125 owned) is €5–10 cheaper and drives RI at genuine 5 V push-pull; Variant B's 2× BSS138 boards leave more spare shift channels for future taps. Identical firmware either way.

## Bonus readback candidate: the volume IC's control bus

The audio block diagram (service manual Part-1) shows the master volume is set through **Q2001/IC401 — an NJW1328/R2A15118FP-class electronic-volume IC** driven by the front-panel µC. The µC→volume-IC control lines (a short serial bus) carry the exact volume setting on every change — sniffing **those** lines (divider-protected, 5 V TTL) may give absolute-volume readback more cheaply than decoding the VFD scan. Capture both buses in the same logic-analyser session and pick whichever decodes cleaner. Pins: audio block diagram + ASP schematic sections.

## Bring-up ordering with this BOM

1. Player first: devkit + AHCT gate + S/PDIF network + power tap (fuse + bulk cap) → flash via USB → OTA afterwards.
2. RI via shifter channel + scan programme (power-off code; verify volume codes ignored).
3. Input taps: IR line, power-rail divider, encoder read, key ladder → ESPHome sensors.
4. Logic-analyser session: VFD lines + µC→volume-IC bus → decide T2 decode vs volume-bus decode.

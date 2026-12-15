# Design notes — TX-SR313 → SendSpin (Music Assistant) player

Advisory rounds 2026-12-14/15. Goal (Sander): ESP **inside the chassis**, powered from the amp, controlling the amp itself (works standalone), audio over coax S/PDIF into the receiver's DSP, Music Assistant over SendSpin, firmware-side announcement switch/switch-back. No IR hardware.

## Verdict

Feasible. The TX-SR313 is a "dumb class" AVR (no network, no RS-232, no 12 V trigger) [5][6], but it has: 3 digital audio inputs (2 optical + 1 coaxial) [5][12], a rear `u REMOTE CONTROL` (RI) jack [12] with a published per-model code table [4], and an always-live standby supply (the unit wakes from ON/STANDBY and accepts RI wake while in standby — the µC, front panel and RI transceiver are standby-powered) [12]. In-chassis power makes the shared-ground argument correct: no galvanic separation needed, so coax S/PDIF is the natural PHY.

## Architecture

1. **Player**: ESP32-WROVER-**IE** (PSRAM + external antenna — see checklist) + ESPHome `sendspin` component (≥2026.3, ESP-IDF only) → `media_source: sendspin` → `media_player: speaker_source` → `speaker: i2s_audio` with `spdif_mode: true` → buffer → **coaxial** digital input [1][2][3].
   - S/PDIF constraints: 44.1 kHz or 48 kHz, stereo, `use_apll: true` (APLL forces classic ESP32; S3 lacks it); plain ESP32 works for the player role with care over RAM (`task_stack_in_psram`, single sample rate) [3][2].
   - PHY: raw 3.3 V I2S pin → 74HC-series buffer → 75 Ω network (~500 mVpp) → coax in; optional pulse transformer. Same `spdif_mode` config, copper end-to-end [3].
   - HA onboarding hands the pairing PSK to MA, so the device appears in MA already paired [2].
2. **Control (input select + power)**: RI jack, 3.5 mm mono, tip = data (TTL), sleeve = GND. With the ESP inside, wire directly to the RI jack terminals — no plug needed. TX-SR313 codes (wongcz): TV/CD 0x70, ON+TV/CD 0x7F, BD/DVD 0x120, ON+BD/DVD 0x12F, AUX 0x20, ON+AUX 0x2F, ON+DOCK 0x17F [4]. One RI frame = power-on AND input select. **No IR fallback exists in this build → the RI scan programme (sweeps 0x0–0xFFF on the real unit) is now load-bearing for the power-off code** (TX-SR304 sibling has 0x1AE/0x1AF; the 313 table doesn't) [4].
3. **Remote listening without IR hardware**: tap the front-panel IR receiver's demodulated output line (the signal feeding the µC) into an ESP GPIO input — check the line's logic level (likely 5 V → divider). The ESP then sees every remote press: updates the input-tracking global and can learn codes. No blaster, no photodiode.
4. **Announcements**: SendSpin has native MA announcement support — while the player's own session plays, MA mixes the announcement into the stream (duck, overlay, restore); no input switch needed [7][9]. When the player is idle, MA hands the announcement to the device pipeline through Home Assistant; ESPHome `speaker_source` `on_announcement` triggers drive the RI switch in firmware [7][8].
   - **Announcement-while-standby case**: if the amp was in standby, the state machine wakes it with RI ON+input (single frame), plays the announcement, then returns it to **standby** (power-off code) — not "back to TV". The firmware must remember prior power state, not just input.
5. **Switch-back memory**: ESPHome globals for current input + prior power state; the IR-line tap (item 3) keeps them in sync with manual remote use. Blind-control caveat: no feedback bus (RI is command-only).
6. **Control placement (Sander's call, 14-12)**: ALL amp control on the ESP — RI transmit, input state machine, idle power-off timer, announcement reactions. HA is the announcement source only; music start/stop switching works with HA entirely down. ESP cannot read amp state back — CEC/RIHD is the only conceivable feedback path, unproven third-party on this model.
7. **Volume**: two layers (see docs/research/volume-and-state.md). Layer 1 — instant, absolute: SendSpin/MA software volume on the player (0–100 %) from HA or voice; the AVR master volume stays at a fixed reference. Layer 2 — physical AVR volume: **front-panel master-volume encoder injection** (the HT-RC430 of this same family has a digital quadrature knob [19]); RI volume is NOT usable — receivers ignore volume/mute codes sent *to* them over RI (those codes are outbound-only, documented across the onkyo-ri ecosystem [16][17]); no discrete IR volume codes exist on Onkyo [18].

## Power — the +5 V standby tap

- A standby supply certainly exists (wake from standby proves it) [12]. The service manual's PSU schematic — Part-11, POWER SUPPLY SECTION, board BAPS-0659 — shows standby-suffixed rails (`+12VD_ST`) and a `POFF` control line, with 5 V-class zener regulation (UDZS4.7B/UDZS5.1B) in the section [10]. The exact +5 V standby rail feeding the MPU board (Part-14) must be read off the schematic and confirmed with a meter.
- It is **not** brought out to any connector or jack — this is a solder tap on the PSU board.
- Procedure: (1) get the service manual [10][11]; (2) identify the +5 V-class standby rail on BAPS-0659 / its feed to the MPU board; (3) unplug, discharge reservoir caps, tap **secondary side only** — the primary side is live mains at all times; (4) measure the rail in standby under the ESP's worst case (Wi-Fi streaming) while watching for sag.
- **Budget warning**: ESP32-WROVER Wi-Fi TX peaks ~350 mA and Espressif asks for ≥500 mA supply capability [13][14]. Standby rails are sized for a µC, display and IR receiver — headroom is the open question, not existence. Add a 470–1000 µF bulk capacitor at the tap and a 500 mA polyfuse; enable modem sleep to cut idle draw.
- Fallback if the rail sags: tiny always-on isolated AC/DC module (HLK-5M05 class) inside the chassis, fed from the switched mains side. Chassis ground stays common — the coax PHY is unaffected.

## In-chassis checklist

- **Antenna**: metal chassis panels attenuate 2.4 GHz severely → WROVER-**IE** with IPEX antenna positioned behind the plastic front panel or through a rear vent gap [13].
- **Heat**: mount away from the transformer and amplifier heatsinks; internal ambient rises well above room temperature under load.
- **Safety**: mains inside; work unplugged, discharge capacitors, never touch the primary side, polyfuse the tap.
- **Standby economy**: the amp's standby draw rises by the ESP's idle draw (order of 1–2 W with Wi-Fi on, less with modem sleep) — estimate, not measured.

## Input-assignment decision rule

ARC audio reaches the TV/CD selector when "Audio Return Ch" is Auto and the TV/CD input is selected [15]. If TV audio routes through the amp, TV/CD must stay free → take another selector (CBL/SAT or Game + OPT2/COAX), whose RI code the 313 table lacks → RI scan or IR-line-learned codes. If TV audio does not route through it, TV/CD + a digital input is free and 0x7F (ON+TV/CD) alone does wake+switch.

## Prerequisites / gates

- **MA ≥ 2.11.0b4** (Sendspin 1.0.0-rc1); installed on HAOS is 2.10.16 stable (latest stable as of 2026-12-14) → switch the add-on to the beta channel. ESPHome ≥ 2026.3 [1].
- Component + protocol experimental; verify sendspin×announcement ducking at bring-up [1][8].
- The original "external box, no board surgery" default was overridden by Sander's explicit in-chassis decision — accepted.

## BOM (indicative)

ESP32-WROVER-IE board ~€10–15, 74HC04 buffer + 75 Ω network + optional pulse transformer, 500 mA polyfuse, 470–1000 µF bulk cap, IPEX antenna, hookup wire → ~€20–25 total.

## Open items

- Confirm ARC usage (does TV audio route through the TX-SR313?).
- Service manual PSU study: exact 5 V standby tap, POFF logic, rail current rating [10][11].
- RI scan on the real unit: power-off code (mandatory), volume/other inputs if wanted.
- RI external component (~50-line bit-bang port of docbender lib) + firmware state machine (input globals, announcement triggers, standby-return logic).
- Optional: CEC/RIHD experiment for power-state feedback (unproven third-party on this model).

## Source list

See [sources.md](research/sources.md) — `[n]` markers in this document index that ledger.

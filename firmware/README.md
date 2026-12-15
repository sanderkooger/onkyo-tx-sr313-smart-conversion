# Firmware — ESPHome (planned)

Status: **not started**. This scaffold defines the firmware contract for the build so implementation can start without re-deriving the design.

## Target hardware

- ESP32-WROVER-**IE** (PSRAM; -IE for the external IPEX antenna — metal chassis kills 2.4 GHz)
- Audio out: `speaker: i2s_audio` with `spdif_mode: true`, `use_apll: true`, 44.1 or 48 kHz stereo → 74HC buffer → 75 Ω network → coax DIGITAL IN of the receiver
- Control out: one GPIO → RI jack (tip = data, TTL level)
- Control in: one GPIO ← front-panel IR receiver demodulated output (expect 5 V logic — use a divider)
- Power: +5 V standby tap on PSU board BAPS-0659 → onboard regulator; bulk cap + polyfuse at the tap

## Component stack (ESPHome ≥ 2026.3, ESP-IDF)

```yaml
# Sketch — full config to be authored at bring-up; see docs/design-notes.md
external_components:
  - source: ./components        # ri_tx: ~50-line bit-bang RI driver (port of docbender/onkyo-ri Arduino lib)

sendspin:                       # MA ≥ 2.11.0b4 on the server (beta channel)
  id: sendspin_hub

media_source:
  - platform: sendspin          # music stream

media_player:
  - platform: speaker_source    # announcement pipeline (fed via Home Assistant)
    on_announcement_start: # → RI switch logic
    on_announcement_end:   # → restore logic

speaker:
  - platform: i2s_audio
    spdif_mode: true
    use_apll: true
    sample_rate: 48000          # or 44100 to keep CD sources unresampled
```

## State machine (firmware-owned; works with HA down)

Globals: `current_input`, `restore_input` (default = TV selector), `prior_power` (on / standby).

| Event | Action |
|---|---|
| sendspin media_source → playing | if `prior_power` = standby or wrong input: RI `ON+<music input>` (single frame, e.g. `0x7F`); hold DAC muted + ~1 s before unmute |
| **VFD decode shows input ≠ commanded input while we own a session** | CEC/RIHD stole the input (TV woke, ARC handshake — no button/remote involved) → re-assert RI `ON+<music input>`; if we own nothing, accept the change and update globals |
| `on_announcement_start`, player idle | RI `ON+<music input>`; remember `restore_input`/`prior_power` |
| `on_announcement_end` | if prior state was another input → RI `ON+<restore_input>`; if prior state was standby → RI power-off (code TBD by scan) |
| **VFD decode is the AUTHORITATIVE state source** | every state global (input, volume, mode, mute) is derived from the decoded display — catches *any* change source (button, remote, CEC/RIHD, ARC); keys/IR taps are optional event accelerators, not state inputs |
| idle timeout (MA idle N minutes) | RI power-off code (TBD — scan 0x0–0xFFF on the real unit; TX-SR304 sibling uses 0x1AE) |

## Receiver-state sensors (HA exposure)

| Entity | Source tier | Detail |
|---|---|---|
| `binary_sensor.avr_power` | T1 | Divider on switched main rail / `POFF` line (PSU schematic BAPS-0659) — exact ON/standby |
| `sensor.avr_volume_db`, `sensor.avr_input`, `sensor.avr_listening_mode`, `binary_sensor.avr_mute` | T2 — **authoritative state source** | **Decided**: sniff `FL-DIN`/`FL-CLK`/`FL-STB` (3-wire serial into the M66005 VFD driver QT703, display board BADIS-0654, service manual Part-10 / PDF page 12) — divider-protected taps, decode the latched writes, segment map by known-state differencing. Ground truth: reflects actual state regardless of change source (incl. CEC/RIHD auto-switching, which keys/IR would miss) |
| front-panel key presses | T2b — optional | KEY1/KEY2/KEY3 ladder lines (BADIS-0655, same schematic page) → ADC with high-impedance dividers; button→voltage map from ladder values (R711–R733). Event accelerator, not state |
| remote-press event | T3 — optional | IR-line tap; with VFD ground truth this only adds reaction speed |

Volume: **Layer 1 = SendSpin software volume (instant, absolute, HA `volume_set`)** — the AVR master volume stays at a fixed reference. Layer 2 = front-panel **master-volume encoder injection** (digital quadrature on this family [19]) for physical volume changes. RI volume/mute codes are outbound-only and ignored by receivers [16][17]; no discrete IR volume codes exist on Onkyo [18]. See docs/research/volume-and-state.md.

## Known code table (TX-SR313, docbender/onkyo-ri)

`0x70` TV/CD · `0x7F` ON+TV/CD · `0x120` BD/DVD · `0x12F` ON+BD/DVD · `0x20` AUX · `0x2F` ON+AUX · `0x170` DOCK · `0x17F` ON+DOCK.
Missing (scan needed): power-off, volume, CBL/SAT, Game. RI frame = one wire, power-on **and** input select in a single frame.

## Bring-up gates

1. MA add-on on the beta channel (≥ 2.11.0b4) before pairing.
2. RI scan first (find power-off), then decide the input selector (ARC occupies TV/CD if TV audio routes through the amp).
3. Standby-rail bench test under Wi-Fi streaming load before final install.
4. Verify sendspin×announcement ducking behaviour at bring-up (component + protocol are experimental).

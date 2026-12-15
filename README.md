# Onkyo TX-SR313 Smart Conversion

Turn a 2012 Onkyo TX-SR313 AV receiver into an autonomous **Music Assistant (SendSpin) player** with an ESP32 built into the chassis — powered by the receiver's own standby supply, controlled through its RI (Remote Interactive) control jack, and fed **coax S/PDIF** so the receiver's own DSP and DACs do all the audio processing.

> **Status: design complete, build not started.** All research, decisions and open questions live in [`docs/`](docs/). Firmware and hardware bring-up are the next phases.

## Architecture

```
 Music Assistant (HAOS, :8095)
        │  SendSpin (websocket, MA ≥ 2.11.0b4)
        ▼
 ┌─────────────────────────── inside the TX-SR313 chassis ───────────────────────────┐
 │  ESP32-WROVER-IE (PSRAM + external antenna)                                        │
 │   ├─ ESPHome sendspin component   ← music stream                                   │
 │   ├─ speaker: i2s_audio           ← spdif_mode, APLL, 44.1/48 kHz stereo           │
 │   │     └─ 74HC buffer → 75 Ω network ──► coax S/PDIF ──► receiver DIGITAL IN       │
 │   ├─ RI bit-bang GPIO ──► rear `u REMOTE CONTROL` jack (tip = data, sleeve = GND)  │
 │   │     └─ 0x7F = ON+TV/CD, 0x12F = ON+BD/DVD … (docbender/onkyo-ri TX-SR313 table)│
 │   ├─ GPIO input ◄── front-panel IR receiver demodulated line (remote listening)    │
 │   └─ 5 V standby tap on PSU board (BAPS-0659) + bulk cap + polyfuse                │
 └────────────────────────────────────────────────────────────────────────────────────┘
```

- **No infrared hardware.** The ESP lives inside the amp; it *listens* to the amp's own IR receiver line to track manual remote use and learn codes.
- **No HA dependency for control.** The firmware state machine (input memory, idle power-off, announcement switch/switch-back) runs on the ESP. Home Assistant is only the announcement *source*.
- **Announcements**: while the player's own music runs, Music Assistant ducks and mixes the announcement into the SendSpin stream. When the receiver is on another input (or in standby), the firmware wakes it with one RI frame (`ON+input`), plays the announcement, and restores the previous input — or returns to standby if standby was the prior state.

## Requirements

| Component | Version | Why |
|---|---|---|
| Music Assistant | ≥ 2.11.0b4 (beta channel) | Sendspin 1.0.0-rc1 protocol required by the ESPHome component |
| ESPHome | ≥ 2026.3 | `sendspin` component (ESP-IDF only) |
| ESP32 | classic (WROVER), **-IE** for external antenna | `spdif_mode` needs APLL (S3 lacks it); PSRAM recommended; metal chassis kills 2.4 GHz |

## Hardware (indicative BOM, ~€20–25)

- ESP32-WROVER-**IE** board (PSRAM, IPEX antenna)
- 74HC-series buffer + 75 Ω S/PDIF network (± pulse transformer)
- 500 mA polyfuse + 470–1000 µF bulk capacitor (standby tap)
- Hookup wire; antenna behind the plastic front panel or through a vent

## ⚠️ Safety

The build involves working **inside a mains-powered appliance**. Unplug, discharge reservoir capacitors, tap only the secondary side of the PSU, never touch the primary side. See `docs/design-notes.md` → *In-chassis checklist*.

## Repository map

| Path | Contents |
|---|---|
| `docs/design-notes.md` | Full design note: architecture, RI codes, power tap procedure, gates, BOM (cited) |
| `docs/conversation/` | The advisory conversations that produced this project (curated transcripts) |
| `docs/manuals/` | Instruction manual + service manual PDFs, with provenance in `MANUALS.md` |
| `docs/research/sources.md` | Source ledger — every claim and where it came from |
| `firmware/` | ESPHome firmware (planned): sendspin + spdif_mode + RI external component + state machine |

## Credits & key references

- [docbender/onkyo-ri](https://github.com/docbender/onkyo-ri) — RI protocol + TX-SR313 code table (wongcz)
- [ESPHome sendspin component](https://esphome.io/components/sendspin/) & [Sendspin build guide](https://www.sendspin-audio.com/build/guide/esphome/)
- [Espressif ESP32-WROVER-E/IE datasheet](https://documentation.espressif.com/esp32-wrover-e_esp32-wrover-ie_datasheet_en.pdf)
- Full ledger: `docs/research/sources.md`

## License

Original content: **MIT** — see [LICENSE](LICENSE). Scope and third-party notices: see [NOTICE](NOTICE) (manuals are Onkyo-copyright, excluded from the MIT grant; the service manual is linked, not hosted).

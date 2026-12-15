# Source ledger

Every `[n]` citation in `docs/design-notes.md` and the conversation transcripts resolves here. Compiled 2026-12-14/15 during the advisory rounds.

| # | Source | Used for |
|---|---|---|
| [1] | <https://esphome.io/components/sendspin/> — ESPHome Sendspin component | MA ≥ 2.11.0b4 gate, ESP32 + ESP-IDF only, experimental status |
| [2] | <https://www.sendspin-audio.com/build/guide/esphome/> — SendSpin build with ESPHome | ESP32-S3+PSRAM target, plain ESP32 "with care", PSK hand-off to MA |
| [3] | <https://esphome.io/components/speaker/i2s_audio/> — ESPHome I2S Audio Speaker | `spdif_mode` (44.1/48 kHz, stereo, `use_apll`, TOSLINK off i2s_dout) |
| [4] | <https://github.com/docbender/onkyo-ri> — docbender/Onkyo-RI | RI protocol, TX-SR313 codes (contributor wongcz), wiring, scan programme; note: power-off/volume codes absent for the 313 (0x1AE/0x1AF belong to TX-SR304) |
| [5] | <https://intl.onkyo.ru/products/av_components/av_receivers/tx-sr313/> — Onkyo official spec page | 3 digital inputs (2 optical + 1 coax), RI dock compatibility, RIHD, 4 HDMI |
| [6] | <https://www.zkelectronics.com/receiver/onkyo-tx-sr313/usa> — zkelectronics terminal table | No RS-232, no 12 V trigger |
| [7] | <https://www.music-assistant.io/integration/announcements/> — Music Assistant announcements | Native announcement support: Sonos, AirPlay, Snapcast, **Sendspin** |
| [8] | <https://github.com/music-assistant/support/issues/6616> — MA support issue | ESPHome Sendspin announcement path via HA, `on_announcement` triggers, ducking is firmware's job |
| [9] | <https://raw.githubusercontent.com/music-assistant/backlog/main/docs/plans/sendspin-native-announcements.md> — MA backlog design | Server-side duck/overlay mix into an active session |
| [10] | <https://www.scribd.com/document/385175467/ONKYO-TX-SR313> — TX-SR313 service manual (scan) | PSU Part-11 (board BAPS-0659, `+12VD_ST`, `POFF`, UDZS zeners), MPU Part-14 |
| [11] | <https://www.eserviceinfo.com/equipment_mfg/Onkyo_5.html> — eserviceinfo listing | Alternative service-manual download ("hfe onkyo tx-sr313 service en") |
| [12] | <https://intl.onkyo.ru/downloads/manuals/pdf/tx-sr313_manual_e.pdf> — instruction manual | `u REMOTE CONTROL` jack, 3 digital inputs, standby wake behaviour |
| [13] | <https://documentation.espressif.com/esp32-wrover-e_esp32-wrover-ie_datasheet_en.pdf> — Espressif datasheet v2.4 | Wi-Fi current-consumption table (§6.4), IPEX antenna on -IE variant |
| [14] | <https://deepbluembedded.com/esp32-wrover-pinout-datasheet-schematic/> — datasheet summary | Table 16 figures: 350 mA Wi-Fi TX peak, ≥ 500 mA supply requirement |
| [15] | <https://www.bhphotovideo.com/lit_files/58772.pdf> — instruction manual (B&H copy) | ARC audio reaches the TV/CD selector ("Audio Return Ch" = Auto) |

## Provenance tiers

- **Official documentation**: [1] [3] [5] [12] [13] [15] and the service manual [10].
- **Community-proven on the exact model**: [4] (TX-SR313 RI table, named contributor), [2] (build guide for the exact component).
- **Aggregators/secondary**: [6] [11] [14].

Known gaps (verify at bring-up): TX-SR313 power-off RI code, CBL/SAT + Game RI codes, third-party-initiated CEC behaviour on RIHD.

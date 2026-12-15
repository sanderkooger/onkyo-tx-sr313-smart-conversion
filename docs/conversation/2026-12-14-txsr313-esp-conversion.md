# Project origin conversation — TX-SR313 → SendSpin ESP conversion

**Date:** 14–15 December 2026
**Participants:** Sander Kooger; A.N.N.A. (Hermes agent profile `anna`)
**Companion advisory session (previous day, buy-vs-build stage):** `@session:anna/local-8c573583ddddd1ae766df452078c6f8e6fb154b6ed72d3325f47ba64275229f8` — see [2026-12-14-cheap-wifi-speakers-prior-advisory.md](2026-12-14-cheap-wifi-speakers-prior-advisory.md).

> **Provenance note.** Sander's messages are verbatim. A.N.N.A.'s replies are reproduced in decision-content form: every claim, number, option and decision is preserved; step-by-step tool-call narration (page fetches, ledger checks, file writes) is abridged. The full live session including tool traffic lives in the Hermes session database.

---

## Exchange 1 — Feasibility

**Sander:**
> Is it possible to intergrate an ESP into my reciever ( onkyio tx-sr313)
> I would like to make it be able to play music for musicassist over sendspin, If possible Controll th erecieeveerr to switch to the right input when it starts playing.
> IF an announcement plays i want it to switch to correct input, then after announcemeent played switch back.
> I would prefeer audio to be proceessed by the DSP of the amp,

**A.N.N.A.:** Yes — feasible, and the DSP preference makes it cleaner. The TX-SR313 is a "dumb class" AVR (no network, no RS-232, no 12 V trigger) but has exactly what the build needs: 3 digital audio inputs (2 optical, 1 coaxial) and an RI control minijack with a published per-model code table (`0x7F` = ON+TV/CD, `0x12F` = ON+BD/DVD, `0x2F` = ON+AUX; one RI frame = power-on AND input select). Proposed architecture: ESP32 (classic, PSRAM — APLL forces classic over S3) + TOSLINK off the I2S pin via ESPHome's native `speaker: i2s_audio` `spdif_mode`, ESPHome `sendspin` component as the MA player; RI one-wire for wake+input; native SendSpin announcements (MA ducks into a running session — no switching; idle-player announcements arrive as a stream → automation switches to the music input on start, back on end via `on_announcement` triggers).

**Gates flagged:** (1) MA must be ≥ 2.11.0b4 (Sendspin 1.0.0-rc1) — server verified at **2.10.16 stable**, so the add-on must move to the beta channel; (2) no feedback bus — "switch back" runs on a remembered last-external-input; (3) open question: does TV audio route through the receiver (ARC lands on the TV/CD selector — if so, music must take another input)?

Cost estimate ~€15–20. Findings filed to the Anna vault, `Active/Onkyo-TX-SR313-SendSpin-ESP.md`.

---

## Exchange 2 — ESP autonomy; the copper→glass→copper challenge

**Sander:**
> I want the ESP to controll the amp as much as possible so it will work on its own too. why does your plan go from copper to glass to copper?

**A.N.N.A.:**

*Autonomy:* agreed — everything moves on-device. Firmware owns: sendspin state triggers → RI frames on music start/stop; `on_announcement_start/end` → RI switch and restore; ESPHome globals for last input; on-board IR receiver listening for manual remote input changes; idle power-off timer; hold-DAC-muted-until-switch sequencing. HA is merely where announcements *originate*. What the ESP physically cannot do alone: read amp state back (RI is command-only), and announcements still need MA/HA alive.

*Copper→glass→copper:* the glass hop was a TOSLINK module, chosen for galvanic isolation (no ground loop from the ESP's PSU), spec-compliant S/PDIF levels (a raw 3.3 V I2S pin into 75 Ω coax is out of spec and may refuse to lock), and €3. The double conversion costs nothing sonically: S/PDIF is self-clocking and the receiver recovers the clock at its end. But the receiver **does** have a coax input, so a pure-copper variant is legitimate: same `spdif_mode` config, 74HC buffer into a 75 Ω network (+ optional pulse transformer). One path that would genuinely be worse: analog DAC in — the receiver re-digitises its analog inputs anyway.

---

## Exchange 3 — In-chassis power; no IR

**Sander:**
> I prefer to not use infrared as the ESP will be inside of the amp.
> I want to know if i can get a source of plus 5v when the amp is in standby, that way we will not have to worry about galvanic seperation

**A.N.N.A.:** Yes — a standby 5 V source exists, but it's a solder tap, not a plug.

- *Why it must exist:* the unit wakes from standby via front panel, IR and RI — the microcontroller, front panel and RI transceiver are standby-powered by definition. The service manual confirms: PSU board **BAPS-0659** (schematic Part-11) carries standby-suffixed rails (`+12VD_ST`) and a `POFF` control line, with 5 V-class zener regulation (UDZS4.7B/UDZS5.1B) in that section. The exact +5 V rail feeding the MPU board (Part-14) must be read off the schematic, then confirmed with a meter.
- *The catch — current budget:* ESP32 Wi-Fi TX peaks ~350 mA, Espressif wants ≥500 mA supply capability; the standby rail is sized for a µC + display + IR receiver. Mitigations: 470–1000 µF bulk cap at the tap, 500 mA polyfuse, modem sleep, and a bench test (amp in standby, ESP streaming, meter on the rail). Fallback: tiny isolated AC/DC module (HLK-5M05 class) inside the chassis.
- *Galvanic reasoning confirmed:* ESP ground = amp ground in one chassis — no loop to isolate, so the PHY locks to **coax S/PDIF** (Sander's copper preference), `spdif_mode` config unchanged, 74HC buffer + 75 Ω network instead of TOSLINK.
- *Consequences of going inside:* no IR hardware at all — control is RI-only, and the power-off RI code scan on the real unit becomes **mandatory** (no IR fallback; the 313 table lacks it). Remote listening comes free: tap the amp's own front-panel IR receiver's demodulated output line into an ESP GPIO (divider for 5 V logic) — the ESP sees every remote press, updates the switch-back memory, and can learn codes with zero added hardware. New state-machine branch: an announcement arriving while the amp is *in standby* wakes it with ON+input, plays, then returns it to **standby** — firmware must remember prior power state, not just input. Physical warning: metal chassis panels kill 2.4 GHz → use the WROVER-**IE** variant with the IPEX antenna behind the plastic front panel or through a rear vent.

---

## Exchange 4 — Project creation (this repository)

**Sander:**
> make a project for this in the ~/project directory,
> Id like to commit this project to github (not lab) under user Sander kooger
> project name Onkyo SR-TX313 smart conversion.
> Place items like readme, but also documents like the service manual in this directory
> Make this conversation part of the project with the repo as porject folder

**A.N.N.A.:** Created the repository locally at `~/project/onkyo-tx-sr313-smart-conversion` — **note the corrected model number**: the receiver is a **TX-SR313** ("SR-TX313" in the request is a transposition; the repo is named for the correct designation). Includes README, design notes, source ledger, both manuals, the conversation records, and a firmware plan scaffold.

---

## Decisions log

| # | Decision | Made by | Date |
|---|---|---|---|
| D1 | ESP integrated **inside** the chassis (overrides the advisory default of an external box) | Sander | 14-12 |
| D2 | All amp control lives in ESP firmware — works standalone; HA is announcement source only | Sander | 14-12 |
| D3 | Audio via **coax S/PDIF** (`spdif_mode`), copper end-to-end; receiver DSP/DACs do all processing | Sander + A.N.N.A. | 14-12 |
| D4 | **No infrared hardware**; remote listening via tap on the amp's own IR receiver line | Sander | 14-12 |
| D5 | Power from the amp's **+5 V standby** domain (solder tap on PSU board), bulk cap + polyfuse | Sander (ask) + A.N.N.A. (procedure) | 15-12 |
| D6 | MA add-on must move to the **beta channel** (≥ 2.11.0b4) before the device can pair | A.N.N.A. (gate) | 14-12 |

## Open questions carried into the build

1. Does TV audio route through the TX-SR313 (ARC on TV/CD)? → decides the music input selector.
2. Exact +5 V standby tap point + rail current rating (service manual PSU Part-11 + meter).
3. RI power-off code for the TX-SR313 (scan programme on the real unit) — mandatory in this build.

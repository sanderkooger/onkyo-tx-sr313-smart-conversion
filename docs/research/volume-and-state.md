# Research — instant volume & receiver-state readback (TX-SR313 build)

Advisory round 2026-12-15. Two questions: (1) can volume be set to a specific level *instantly* — hidden remote codes or otherwise; (2) how much receiver state can the ESP know, to expose to Home Assistant. Citation markers resolve to [docs/research/sources.md](sources.md).

## Question 1 — instant absolute volume

**Findings (all negative on "hidden absolute codes", positive on the design):**

1. **No discrete IR volume codes exist on Onkyo AVRs.** Installer consensus on RemoteCentral (2010): no discrete volume presets in the IR set; the only route on models that have it is serial (RS-232) — the TX-SR313 has none [18].
2. **RI volume codes are outbound-only — the receiver ignores them from external devices.** The RI ecosystem documents this repeatedly: volume up/down (0x1A2/0x1A3), mute (0x1A4), unmute (0x1A5) and power-off (0x1AE) are codes the receiver *transmits* on its RI port when the remote is used (found by oscilloscope), but "the receiver will not react to these codes when they are sent from an external device, effectively making it impossible to control its volume through RI signals" — ahaack/onkyo-rpi [16], node-red-contrib-onkyo-ri (pitfall: volume only worked per-input on some models, never receiver-wide) [17], and model tables in docbender/Onkyo-RI [4]. Our RI scan on the real unit can still confirm, but the expectation is set: **RI volume/mute = ruled out.**
3. **No Power-On Volume setting on the TX-SR313.** The instruction manual text layer has no such setting (checked 2026-12-15; the feature exists on newer/higher models like TX-NR709 but not here) [12]. The receiver does remember its last volume across standby.

**Design answer — two-layer volume:**

- **Layer 1 (instant, absolute — the answer to the question):** the SendSpin player's own software volume. MA volume 0–100 % is applied digitally to the stream on the ESP — setting it is instant, absolute, and already exposed to Home Assistant as the player's volume. The AVR master volume becomes a **set-and-forget reference** (set once by hand; the unit remembers it through standby). Digital attenuation on a 16→24-bit S/PDIF path is transparent at typical listening attenuations.
- **Layer 2 (physical AVR volume, when wanted): front-panel encoder injection.** The family service manual covers the HT-RC430, and a documented project interfaced exactly this front panel with an ESP32: the master-volume knob is a **standard digital quadrature encoder** [19]. Injecting A/B quadrature pulses into the encoder inputs is electrically identical to turning the dial — fast, silent, no IR, no RI, no step-counting heuristics. Pin locations come from the service manual's MPU section (in this repo). The front-panel keyboard is a resistor ladder on a few lines, so key presses (mute, input) are injectable the same way [19].
- Fallback alternative to encoder injection: generate 38 kHz-modulated NEC frames onto the demodulated-IR line that feeds the µC — electrically indistinguishable from the remote. More fiddly (carrier + framing) than quadrature; treat as plan B.

## Question 2 — receiver state readback (tiers)

| Tier | What | How | Effort | Exactness |
|---|---|---|---|---|
| **T1 Power** | ON vs standby | Divider tap on a switched main rail (or the `POFF` line) → ESP GPIO. PSU schematic BAPS-0659 (in repo) shows which rails are standby vs switched. | Low | Exact, binary |
| **T2 Display bus sniff** | **Displayed volume (absolute dB), input name, listening mode, mute icon** — everything the panel shows | Sniff the front-panel VFD driver lines (grid/data, usually a serial stream to a driver IC). Precedents: ESPTimeCastVFD tapped a set-top box's VFD SPI lines with an ESP32 [20]; jodoll reverse-engineered a Marantz device bus into a full ESPHome external component [21]. Pins from the service manual MPU section; capture with a logic analyser, build the segment map, decode in firmware (ESP32 RMT/pulse counters are built for this). | High (KARL reverse-engineering project) | Exact (it reads the actual display) |
| **T3 IR-line tap** | Remote-press tracking (input/volume counters stay in sync with manual use) | Already in the plan: tap the demodulated IR-receiver output into a GPIO. | Low | Heuristic (counter-based) |
| **T4 CEC via existing CoreELEC box** | Volume %, mute, power status — readback with **zero new hardware** | libcec `cec-client` on the CoreELEC box (already on an AVR HDMI input): `[gas]` = Get/Set audio status incl. volume % + mute; `[pow] 5` = AVR power status [22]. Gate: verify RIHD honours a third-party initiator (the libcec issue thread shows the exact `tx 15:8f` → `51:90` power-status exchange [22]). If it works, a small bridge (CoreELEC → MQTT/HA) stands up quickly. | Medium (experiment + bridge) | Exact if RIHD cooperates |
| — RI readback | none | RI is command-only; volume codes are outbound-only [16][17] | — | — |

**Recommended sequence:** T1 + T3 at first bring-up (wires + one divider each), T4 as a same-weekend experiment (existing hardware, five-minute test), T2 as the flagship reverse-engineering sprint once the player works — it is the difference between "we think the receiver is at -23 dB" and *knowing*.

## Home Assistant exposure

ESPHome entities fall out of the tiers: `binary_sensor.avr_power` (T1), `sensor.avr_volume_db`, `sensor.avr_input`, `sensor.avr_listening_mode`, `binary_sensor.avr_mute` (T2), remote-press counters (T3). Instant volume from HA/voice = Music Assistant player `volume_set` (Layer 1); physical volume nudges = encoder injection service (Layer 2). State readback means HA no longer guesses: automations can condition on real AVR state instead of the last commanded value.

## Bring-up test list (this round)

1. RI scan on the real unit: expect power-off + input codes; expect volume/mute codes to be **ignored** (record results either way).
2. Locate master-volume encoder + front-panel keyboard ladder lines in the service manual MPU section; capture with a logic analyser.
3. Identify VFD driver IC + data lines in the MPU section; logic-analyser capture.
4. On CoreELEC: `sudo systemctl stop kodi` (free the CEC bus), then `echo 'scan' | cec-client -s -d 1`, `echo 'gas' | cec-client -s -d 1`, `echo 'pow 5' | cec-client -s -d 1` — does the AVR answer with audio status?
5. Identify the switched main rail for the T1 divider tap in the PSU schematic.

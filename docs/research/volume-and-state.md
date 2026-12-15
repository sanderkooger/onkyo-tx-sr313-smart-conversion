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
| **T2 Display bus sniff — AUTHORITATIVE STATE SOURCE** | **Displayed volume (absolute dB), input name, listening mode, mute icon** — everything the panel shows | **RESOLVED — decided from the schematic.** The VFD tube (Q7002/QT702, 16-BT-162GNK-class) is driven by a dedicated **Mitsubishi M66005 driver IC (QT703)** on the display board (BADIS-0654, service-manual Part-10, PDF page 12). The µC talks to it over a **3-wire serial bus with named nets: `FL-DIN` (pin 48), `FL-CLK` (pin 47), `FL-STB` (pin 46)**, routed to BAETC-1075/BAETC-1100 on the main board (Part-5). Tap those **three 5 V TTL lines** (dividers into ESP GPIOs; ESP32 RMT for capture) and decode the latched serial writes — the driver handles all high-voltage multiplexing, so we never touch the −30 V/−24 V rails or the grid/anode pins. Segment→character map built by known-state differencing (feed the receiver known input/volume/mode states, diff the DIN bitstreams). | Medium (3 taps + a decoder component; no HV, no scan reconstruction) | Exact — and **ground truth**: it reflects the actual state no matter what *caused* the change (button, remote, CEC/RIHD auto-switch, ARC handshake) — keys and IR would miss CEC-initiated changes entirely |
| **T2b Front-panel keys** (optional) | Manual button presses (mute, listening-mode, input buttons) | The switch board (BADIS-0655, same Part-10 schematic) multiplexes **KEY1/KEY2/KEY3** ladder lines to one ADC each: KEY1 = TONE/DIMMER/MEMORY/LISTENING MODE/MOVIE-TV/MUSIC/GAME (R711–R717), KEY2 = DISPLAY/SETUP/RETURN/TUNING±/PRESET (R719–R725), KEY3 = SPEAKERS A-B/DIRECT/STEREO/PURE AUDIO (R727–R733); ladder values 1 k–150 k give unique voltages per button. High-impedance divider per line into ESP ADC. **Demoted to optional**: VFD decode already reports the *result* of any press; keys only add instant reaction and a manual-interaction hint. | Low | Exact per press — but event-only, not state |
| **T3 IR-line tap** (optional) | Remote-press tracking | Demodulated IR-receiver output into a GPIO. **Demoted to optional** for the same reason: with the VFD as ground truth, remote presses are already reflected in decoded state; the tap only adds pre-display reaction speed and a "someone used the remote" hint. | Low | Heuristic |
| ~~T4 CEC via CoreELEC~~ | ~~volume %, mute, power~~ | **Rejected by Sander** — requires an external device (CoreELEC) on the AVR's HDMI bus; state must come from inside the receiver. Kept here only as an archived alternative. | — | — |
| — RI readback | none | RI is command-only; volume codes are outbound-only [16][17] | — | — |

**Recommended sequence:** T1 + T3 + T2b at first bring-up (wires + dividers only), T2 next — three named taps (`FL-DIN`/`FL-CLK`/`FL-STB`) and a known-state differencing session to build the segment map. That yields exact volume/input/mode readback fully from inside the receiver. The volume-IC control-bus sniff (NJW1328/R2A15118FP, audio block diagram Part-1/ASP sections) remains the fallback candidate if the VFD decode drags.

## Discrete power on/off — research result (2026-12-15)

Question: do separate ON and OFF codes exist (hidden remote/IR codes), even though the remote only has a toggle?

- **RemoteCentral's Onkyo library has "Power On"/"Power Off" pronto entries** — but they fail validation: the "Power On" frame decodes **bit-identical to the library's own CD-input frame** (both 15-bit Onkyo word 0x25DB, same device, within capture jitter), i.e. a mislabelled capture. The section itself carries the caveat "Discrete power does not exist for older units" [18 RC power-control page].
- **The community IR databases show only a toggle.** irdb (Integra = Onkyo's sister brand, same IR space): NEC1/NEC2 device 210 (0xD2)/subdevice 109, function **POWER (toggle, fn 4)** — no discrete ON/OFF rows [16-adjacent database]. openinfrared's Integra/Onkyo sets likewise expose discrete codes only for the **12 V trigger** feature (TRIGGER A/B/C ON/OFF), not main power.
- **RI family precedent:** discrete power DOES exist on the RI bus — TX-SR304: 0x1AE (off) / 0x1AF (on+input); TX-SR500E: 0x1AE/0x1AF; HT-R340: 0x1AE worked only per-input. The TX-SR313 table lacks them, and power codes were input-dependent on one family member — so the **RI scan on the real unit is the definitive test** (expect 0x1AE/0x1AF to work, possibly input-gated).

**Design conclusion — we don't need discrete codes at all:** with T1 (rail) + T2 (VFD) state feedback, the toggle becomes deterministic. "Power on" = if rail says standby, send toggle, then *verify* the rail flipped (retry once after 2 s if not). "Power off" = mirror image. Discrete semantics through state verification, one code. The RI scan may still hand us a true discrete pair (0x1AE/0x1AF) as a bonus — take it if the scan finds it.

## Home Assistant exposure

ESPHome entities fall out of the tiers: `binary_sensor.avr_power` (T1), `sensor.avr_volume_db`, `sensor.avr_input`, `sensor.avr_listening_mode`, `binary_sensor.avr_mute` (T2), remote-press counters (T3). Instant volume from HA/voice = Music Assistant player `volume_set` (Layer 1); physical volume nudges = encoder injection service (Layer 2). State readback means HA no longer guesses: automations can condition on real AVR state instead of the last commanded value.

## Bring-up test list (this round)

1. RI scan on the real unit: expect power-off + input codes; expect volume/mute codes to be **ignored** (record results either way).
2. Locate master-volume encoder + front-panel keyboard ladder lines in the service manual MPU section; capture with a logic analyser.
3. Identify VFD driver IC + data lines in the MPU section; logic-analyser capture.
4. On CoreELEC: `sudo systemctl stop kodi` (free the CEC bus), then `echo 'scan' | cec-client -s -d 1`, `echo 'gas' | cec-client -s -d 1`, `echo 'pow 5' | cec-client -s -d 1` — does the AVR answer with audio status?
5. Identify the switched main rail for the T1 divider tap in the PSU schematic.

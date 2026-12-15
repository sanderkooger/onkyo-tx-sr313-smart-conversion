# Prior advisory — cheap WiFi speakers → TX-SR313 (buy-vs-build stage)

**Date:** 14 December 2026 (morning)
**Session:** `@session:anna/local-8c573583ddddd1ae766df452078c6f8e6fb154b6ed72d3325f47ba64275229f8` ("Cheap WiFi speakers for Music Assistant")
**Outcome:** Sander rejected the buy-a-box route and chose the in-chassis ESP build documented in this repository. This file records the stage of the project where the TX-SR313 was first properly surveyed.

## What was established

1. **No finished brand-name WiFi speakers with native SendSpin were on shelves** (protocol hit 1.0-RC September 2026; partners: Home Assistant/Nabu Casa, ESPHome, LedFx, Apollo). Adapter route considered: Apollo CAST-1 (~€35) into a free analog input.
2. **Model correction:** the receiver is an **Onkyo** (TX-SR naming), not Harman Kardon — matters because its control tricks (RI jack, RIHD/CEC) are Onkyo-specific.
3. **The amp is a "dumb" AVR:** HDMI ARC to the TV, no network.
4. **ARC occupies the TV/CD input** — the manual is explicit that ARC audio requires selecting TV/CD. TV/CD is therefore untouchable for music injection.
5. **Energy profile** (from the manual): ~40 W no-sound idle vs **0.3 W standby** — automating standby saves on the order of €96/year versus leaving it on 24/7. This is why control-driven soft standby (RI/IR power-off on idle) beats mains-cutting, and why the in-chassis build later inherited the "return to standby on idle" requirement.
6. **RI jack discovery:** the community RI table has TX-SR313-specific codes; a single RI frame carries power-on AND input select (`0x2F` = ON+AUX verified in that round). This became the seed of the current build's control plane.

## Why Sander moved on

Off-the-shelf adapters can't power-cycle or input-switch the amp themselves, and the IR-standby design would have needed a Broadlink-style blaster. The in-chassis ESP does both jobs with one wire and no IR hardware — the rest of this repository is that build.

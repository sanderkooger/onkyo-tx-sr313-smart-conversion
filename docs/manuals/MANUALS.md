# Manuals

| File | What | Provenance |
|---|---|---|
| `onkyo-tx-sr313-instruction-manual-en.pdf` | Owner's/instruction manual (EN) | Downloaded from Onkyo's own server, 2026-12-15: <https://intl.onkyo.ru/downloads/manuals/pdf/tx-sr313_manual_e.pdf> |
| `onkyo-tx-sr313-service-manual.pdf` | Full service manual incl. schematics (88 pages) — **PSU schematic is Part-11, board BAPS-0659; MPU section is Part-14** | Downloaded from Elektrotanya, 2026-12-15: <https://elektrotanya.com/onkyo_tx_sr313.pdf/download.html>. Elektrotanya terms: free for **personal use only**, do not sell or rehost commercially. |

Mirrors/alternatives for the service manual, if the copy here is ever missing:

- Scribd (page images): <https://www.scribd.com/document/385175467/ONKYO-TX-SR313>
- eServiceInfo listing: <https://www.eserviceinfo.com/equipment_mfg/Onkyo_5.html> ("hfe onkyo tx-sr313 service en")

**First study targets for the power tap**: Part-11 PSU schematic — locate the +5 V-class standby rail (5 V-class zener regulation is visible in that section) and the `POFF` control line; then Part-14 (MPU) for the feed into the microcontroller board. Measure everything with a meter before soldering.

# Manuals

| File | What | Provenance |
|---|---|---|
| `onkyo-tx-sr313-instruction-manual-en.pdf` | Owner's/instruction manual (EN) | Downloaded from Onkyo's own server, 2026-12-15: <https://intl.onkyo.ru/downloads/manuals/pdf/tx-sr313_manual_e.pdf> |
| `onkyo-txsr313-family-service-manual.pdf` | Full service manual incl. schematics — **the shared family document** (title blocks: TX-SR313/HT-R391/HT-R358/HT-R558/HT-RC430; this copy carries the HT-R558 cover, `FC_HTR558_E`). Contains the PSU schematic **Part-11, board BAPS-0659** (`+12VD_ST`, `POFF`, UDZS zeners verified present in the text layer) and the MPU section Part-14. **Local copy only — deliberately NOT in this public repo** (Onkyo copyright; mirror sites distribute it for personal use only). | Downloaded 2026-12-15 from <https://www.radioedintorni.it/Immagini/Radiomeccanico/Riparatore/Onkio-HT-R558/ONKIO_HT_R558_%20Service_Manual.pdf> (2.4 MB, same file Elektrotanya lists as "ONKYO TX SR313", 88 pages) |

Mirrors/alternatives, if the copy here is ever missing:

- Elektrotanya (bot-walled to automation; fine in a normal browser): <https://elektrotanya.com/onkyo_tx_sr313.pdf/download.html>
- Scribd (page images): <https://www.scribd.com/document/385175467/ONKYO-TX-SR313>
- eServiceInfo listing: <https://www.eserviceinfo.com/equipment_mfg/Onkyo_5.html> ("hfe onkyo tx-sr313 service en")
- Elektroda file page (HT-R391 variant): <https://files.elektroda.pl/1119006,onkyo-htr-391-service-manual.html>

**First study targets for the power tap**: Part-11 PSU schematic — locate the +5 V-class standby rail (5 V-class zener regulation is visible in that section) and the `POFF` control line; then Part-14 (MPU) for the feed into the microcontroller board. Measure everything with a meter before soldering.

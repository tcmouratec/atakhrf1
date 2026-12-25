# atakhrf1

<img width="1192" height="1068" alt="layout-5a" src="https://github.com/user-attachments/assets/168db6cb-6c5a-40ed-a7e9-d2dbb759ec0d" />
<img width="1776" height="1068" alt="layout-6" src="https://github.com/user-attachments/assets/48665e72-7286-4c11-b1eb-50f3b1851245" />


# atakhrf1

**ATAK plugin for Android that turns a HackRF One into a spectrum analyzer, drone/RF detector and RSSI direction finder, with output to the TAK map as Cursor-on-Target (CoT).**

🇧🇷 [Leia em português](README.pt-BR.md)

Phone and tablet · ATAK-CIV 5.6 and 5.7 · Receive-only · Free

<img width="1500" height="900" alt="layout-9-1 18-idioma-droneid" src="https://github.com/user-attachments/assets/b64930fd-b9cb-493c-82cb-191c5ebf4a74" />
*Illustrative mockup of v1.18 (made-up values), not a capture of the running plugin.*

## Download

Get the signed plugin from **[Releases](../../releases)**. Pick the APK that matches your ATAK version (a plugin only loads in the ATAK version it was built for):

| Your ATAK-CIV | Download |
|---|---|
| **5.7** | [v1.18.3](https://github.com/tcmouratec/atakhrf1/releases/download/1.18.3/ATAK-Plugin-atakhrf1-1.18.3--5.7.0-civ-release.apk) |
| **5.6** | [v1.18.2](https://github.com/tcmouratec/atakhrf1/releases/download/1.18.2/ATAK-Plugin-atakhrf1-1.18.2--5.6.0-civ-release.apk) |

Older versions: [v1.16.2 (ATAK 5.7)](../../releases/tag/v1.16.2) · [v1.16.1 (ATAK 5.6)](../../releases/tag/v1.16.1).

The APKs are signed by the TAK.gov Third Party Pipeline, so they load in the **Play Store ATAK-CIV**. Uninstall any locally built (debug) version first. The SHA-256 of each file is in its release notes.

## What it does

### Scan
- Live spectrum and waterfall from a HackRF One over USB OTG.
- Interest categories (Drones, Cell, Radios, ISM) and band presets, with scan modes per category.
- Drone signature database, general and burst scans, with detections highlighted.
- **DJI DroneID (I/Q) mode** (v1.18): receives I/Q at 15.36 Msps and sweeps the DroneID frequencies in 2.4 and 5.8 GHz (13 from public research, plus 3 extras in *wide scan*). It detects the burst (~0.64 ms), checks the OFDM structure (cyclic prefix, 9 symbols) and the Zadoff-Chu sequence. An **amber** card means "DroneID present (not decoded)"; **red** means "confirmed". It produces a CoT, a Catalog entry and an alert. **Record DroneID (I/Q)** saves 3 s at 15.36 Msps (~92 MB) for analysis on a PC (Inspectrum, GNU Radio).
- **Digital drone video links** (v1.17): classified by width (DJI/Walksnail 25 and 50 Mbps, HDZero), digital channel and continuity, which separates them from 5 GHz Wi-Fi. Own profile for the 5.1 and 5.2/5.3 GHz bands. The video itself is not decoded or shown.
- Listen to FM/AM, inspect a 1 MHz window, and record 5 s of I/Q (`.cs8` + `.json`). Recordings are never deleted automatically.

### Hunt
- RSSI direction finding for **fixed-frequency** links, with live output on the ATAK map.
- The line shows direction only and the circle shows uncertainty. Neither is a guarantee of the source position.

### AI (optional, online only)
- A second opinion on a detection. Never required, and the plugin works fully offline without it.
- Works with Anthropic and OpenAI-compatible endpoints.
- Cautious verdicts: it never identifies a person or a specific transmitter.

### Catalog
- Persistent frequency catalog with CSV export.
- Send entries to the map. The marker is not the position of the source.

### Map and diagnostics
- Stable CoT identifiers. No position is published without a GPS fix.
- **Clear** removes the plugin's items from the ATAK map.
- Periodic diagnostic snapshots.

### Language
- **Config. > Idioma / Language:** Auto (default), Português or English. It applies instantly to the whole panel, the analysis texts, the labels sent as CoT and the AI answer.

## Limitations

- **Receive-only.** The plugin never transmits.
- **DroneID detects presence only.** Serial number and drone/pilot position are **not decoded yet** (planned for a later version). Newer models without open DroneID may show up only as energy.
- Digital video links are classified, not decoded.
- Hunt works only for links that stay on one frequency. It does not follow frequency hopping.
- **Not yet field-tested with a real drone.** Automated PC tests and compilation against the ATAK SDK pass.
- Results are indications for an operator, not proof. Always confirm by other means.
- Check the radio-monitoring rules of your country before use.

## Requirements

- ATAK-CIV 5.6 or 5.7 on Android (phone or tablet), HackRF One, USB OTG.

## Support the project

The plugin is free. If it helps your team, consider supporting the work:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/tiagoufbao)

Or with a Pix donation (Brazil): `tiagoufba@gmail.com`

## Terms of use

The plugin is distributed free of charge, **as binary only, as is and without warranty**. The source code is not published. You may use it and share the unmodified, signed APK. Do not modify, resell or decompile it. You are responsible for using it in line with the laws of your country.

## Third-party software

- [libusb](https://libusb.info/), LGPL-2.1
- [libhackrf](https://github.com/greatscottgadgets/hackrf), BSD-3-Clause

## About

Made by Tiago (Salvador, Brazil). Independent project, not affiliated with the TAK Product Center. ATAK and TAK are products of the TAK Product Center.


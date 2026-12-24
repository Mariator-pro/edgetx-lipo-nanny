# Lipo Nanny _(edgetx-lipo-nanny)_

![Lipo Nanny: EdgeTX Lua widget that watches the flight battery](docs/banner.png)

EdgeTX Lua widget that watches your flight battery and tells you when to return and when to land.

[![License: GPL v2](https://img.shields.io/badge/License-GPL_v2-blue.svg)](LICENSE)
[![EdgeTX](https://img.shields.io/badge/EdgeTX-%E2%89%A5%202.11-brightgreen)](https://edgetx.org)
[![ExpressLRS](https://img.shields.io/badge/ExpressLRS-%E2%89%A5%203.0-orange)](https://www.expresslrs.org)
[![GitHub issues](https://img.shields.io/github/issues/Mariator-pro/edgetx-lipo-nanny)](../../issues)
[![GitHub last commit](https://img.shields.io/github/last-commit/Mariator-pro/edgetx-lipo-nanny)](../../commits/main)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-support-yellow?logo=buy-me-a-coffee&logoColor=white)](https://www.buymeacoffee.com/mariatorpro)

---

## 📚 Table of Contents

- [🎯 What it does](#-what-it-does)
- [📋 Compatibility](#-compatibility)
- [🧰 Requirements](#-requirements)
- [📥 Install](#-install)
- [✨ Usage](#-usage)
- [⚙️ Configuration](#️-configuration)
- [🛠️ Troubleshooting](#️-troubleshooting)
- [💾 Your data](#-your-data)
- [📖 More documentation](#-more-documentation)
- [🤝 Contributing](#-contributing)
- [⚠️ Disclaimer](#️-disclaimer)
- [📄 License](#-license)

---

## 🎯 What it does

A battery noticed too late costs cells or the whole model, and in flight the voltage alone is a poor guide because it sags with every punch of the throttle. Lipo Nanny counts the capacity you have used instead and speaks up on its own, so you can keep your eyes on the model.

<p align="center">
  <img src="docs/img/widget-flight.png" width="340" alt="Flight page: 64 % remaining, timer, bar with both thresholds, pack and cell voltage, capacity left and current">
</p>

- **Two warnings on the way down:** *battery low* at 30 % for the way home and *battery critical* at 20 % for landing. Both thresholds can be changed, also for a single battery.
- **Two warnings before it goes wrong:** *battery not charged* when you plug in an almost empty pack, *no battery selected* when you arm without choosing one.
- **Right from the first second:** the resting voltage tells how full the pack was when you plugged it in, for LiPo, LiPoHV and LiIon.
- **Knows your packs:** it picks the matching pack by itself, or you choose it with the sticks. Two packs in parallel work too.
- **Looks after aging packs:** cycles, total mAh, lowest cell voltage and last use are counted per pack. Set a pack's wear, and every warning comes earlier.
- **Time left:** instead of the EdgeTX timer, the flight page can show how long the pack will last at your current flying style.

The widget switches pages on its own, no button needed:

<table>
  <tr>
    <td align="center"><img src="docs/img/widget-waiting.png" width="260" alt="Waiting page: no battery connected"></td>
    <td align="center"><img src="docs/img/widget-preflight.png" width="260" alt="Preflight page: cell voltage, pack voltage, remaining capacity and PACK READY"></td>
    <td align="center"><img src="docs/img/widget-end.png" width="260" alt="Post-flight page: used capacity, cycles, charge, last cell voltage and maximum current"></td>
  </tr>
  <tr>
    <td align="center"><b>Waiting</b><br>no battery connected</td>
    <td align="center"><b>Preflight</b><br>is this pack good to go?</td>
    <td align="center"><b>Post-flight</b><br>how the pack did</td>
  </tr>
</table>

---

## 📋 Compatibility

| Component  | Minimum Version | Tested On | Test Hardware |
|------------|-----------------|-----------|---------------|
| EdgeTX     | v2.11           | v2.12.6   | Radiomaster TX15, Radiomaster TX16S MK3 |
| ExpressLRS | v3.0.0          | v4.1.0    | Radiomaster RP1 V2, RP3 V2, RP4TD |

> Tested on real hardware with Betaflight and ExpressLRS. INAV, ArduPilot, TBS Crossfire, ImmersionRC Ghost and FrSky ACCESS were only checked in the source code. The [compatibility page](docs/compatibility.md) lists what works and which settings each of them needs.
>
> Do you fly one of them? A short report helps a lot, working or not: please [open an issue](../../issues).

---

## 🧰 Requirements

- A **color-display radio** running **EdgeTX 2.11 or newer**.
- A **flight controller** that measures battery voltage and current and sends them as telemetry. Lipo Nanny needs the voltage and the used capacity (or the remaining percent). Without the current it still warns, but cannot show the time left.
- The telemetry sensors on the model: power it up, then run **Model Settings → Telemetry → Discover new sensors** once.

---

## 📥 Install

### 1. Copy the files to the SD card

Copy these folders 1:1 into the root of the SD card:

```
SCRIPTS/
├── LIPONY/                 ← battery logic and Flight Bag settings
├── FLIGHTBAG/              ← Flight Bag pages
└── TOOLS/
    └── FLIGHTBAG.lua       ← Tools menu entry
WIDGETS/
└── LIPONY/
    └── main.lua            ← widget
SOUNDS/
└── en/
    └── SCRIPTS/
        └── LIPONY/         ← the announcements (.wav)
```

The sound files always live under `/SOUNDS/en/SCRIPTS/LIPONY/`, no matter which language your radio is set to. Restart the radio afterwards.

> **Updating from 1.x?** Your batteries, thresholds and statistics are converted. Flight Bag removes the old "Lipo Nanny" entry from the Tools menu on its first start. If it is still there, delete `/SCRIPTS/TOOLS/LIPONY.lua` and `LIPONY.luac` by hand.

### 2. Set up your batteries

Open **SYS → Tools → Apps → Flight Bag**:

1. Tap the Lipo Nanny icon and press **Create** (first time only).
2. **Batteries**: add a battery with manufacturer, chemistry, cells, capacity and its packs.
3. **Models**: add the current model, set its cell count and assign the batteries it flies.
4. Only with FrSky: choose the sensors under **Models → Sensors**, see [Compatibility](docs/compatibility.md#frsky-access-only).

### 3. Add the widget

1. Open the model's screen settings and add the widget **Lipo Nanny** to a zone. Zones of **half the screen width** suit it best, above all the layout `2×2`. In shorter zones (`2×3`, `2×4`) it leaves out the less important rows.
2. *(Optional)* Adjust the look in the widget settings:
   - **Theme**: `Dark` or `Light`.
   - **Transparency**: how much of the radio theme shows through (light theme only): `0%` opaque, `100%` no overlay.
   - **Accent**: color of headings and selection: `Default` (green), `Theme` (the focus color of your EdgeTX theme) or `Custom` (the color under **AccentColor**).

> ⚠️ Place the widget on **one screen only**, and not on a model that uses [Flight Wingman](https://github.com/Mariator-pro/edgetx-flight-wingman), which has Lipo Nanny built in. Otherwise every announcement plays twice. The warnings come even while another screen is showing.

---

## ✨ Usage

1. **Plug in the battery** and leave the throttle alone for 3 seconds. If more than one pack fits, choose yours: elevator moves the cursor, aileron held right for 1 s confirms.
2. **Check the pack:** `PACK READY` means there is enough in it. The flight page comes when you arm, at the latest after 15 s.
3. **Fly.** Turn back at *battery low*, land at *battery critical*.
4. **Unplug the battery:** the post-flight page shows for 30 s how the pack did, and the flight is added to its statistics.

Every page, value and announcement is explained in the [usage guide](docs/usage.md).

---

## ⚙️ Configuration

All settings are made in **Flight Bag**, the settings tool shared by Lipo Nanny, Link Sentinel, GPS Homer and Flight Wingman (**SYS → Tools → Apps → Flight Bag**). Thresholds, sounds, vibration and display options are set there; after **Save** they apply within a few seconds, no restart needed. Every page and row is described in the [Flight Bag guide](https://github.com/Mariator-pro/edgetx-flight-wingman/blob/main/docs/flightbag.md).

---

## 🛠️ Troubleshooting

- **"Configuration error / Please check Tool Flight Bag":** something is not set up yet. Open Flight Bag and tap the Lipo Nanny icon, its popup names the problem.
- **"Core missing / Reinstall Lipo Nanny":** the folder `/SCRIPTS/LIPONY/` is not on the card. Copy the folders again.
- **Every announcement plays twice:** the widget is on two screens, or Flight Wingman runs on the same model. Keep one.
- **No announcement:** check **Sounds** and the sound of the warning on Flight Bag's **Alerts** page.

All messages and their fixes: [Troubleshooting](docs/troubleshooting.md).

---

## 💾 Your data

Settings, batteries, models and pack statistics are kept in one file, `/SCRIPTS/LIPONY/config.lua` on the SD card, written by Flight Bag when you save and by the widget after a flight. Copy it to keep a backup. An update never replaces it. If you add the sensors `LNst` and `LNpk` to the model, EdgeTX also writes the warning level and the pack into its SD logs. Nothing leaves the radio.

---

## 📖 More documentation

- [Usage guide](docs/usage.md): pages, pack selection, announcements, cycles and wear.
- [Compatibility](docs/compatibility.md): flight controllers and radio links with the settings they need.
- [Troubleshooting](docs/troubleshooting.md): every message and its fix.
- [Flight Bag guide](https://github.com/Mariator-pro/edgetx-flight-wingman/blob/main/docs/flightbag.md): every page and row of the settings tool.

---

## 🤝 Contributing

Found a bug or have an idea for an improvement? Please [open an issue](../../issues) on GitHub. Pull requests are welcome too. Changes to Flight Bag belong in [edgetx-flight-wingman](https://github.com/Mariator-pro/edgetx-flight-wingman), this project ships a copy.

---

## ⚠️ Disclaimer

This project is provided **as is** and is meant as an additional aid only. It does **not** replace your own battery management, your judgement, or the safety mechanisms of your radio, receiver and flight controller. Always land with a safe reserve. Use at your own risk.

---

## 📄 License

GPL-2.0-only, © Mariator-pro. See [LICENSE](LICENSE).

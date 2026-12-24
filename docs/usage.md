# Usage

What Lipo Nanny shows and says during a flight, page by page. Setting it up is described in the [README](../README.md#-install), the settings in the [Flight Bag guide](https://github.com/Mariator-pro/edgetx-flight-wingman/blob/main/docs/flightbag.md).

## Pages

The widget changes its page on its own.

| Page | When |
|---|---|
| **Waiting** | No battery connected, or the pack is still being detected. |
| **Preflight** | A pack is chosen, the model has not flown yet. |
| **Flight** | As soon as you arm, or after `PACK READY` has shown for 15 s without a break. It stays when you disarm between two take-offs. |
| **Post-flight** | For 30 s after you unplug the battery, then back to waiting. Plugging in the next pack starts a new flight at once. |

A red dot in the top right corner pulses while telemetry arrives. A dropout shorter than 1.5 s changes nothing else on the page (only the waiting page switches to `No Battery connected` at once).

### Waiting

| Status line | Meaning |
|---|---|
| `No Battery connected` | No link to the model. |
| `Calculating` | Connected. For 3 s Lipo Nanny lets the voltage settle. Keep the throttle down, a loaded pack looks emptier than it is. |
| `USB connected` | The flight controller runs from a USB cable and reports no battery. |

### Preflight

<p align="center">
  <img src="img/widget-preflight.png" width="340" alt="Preflight page with cell voltage, pack voltage, bar, remaining capacity and PACK READY">
</p>

Shows the voltage per cell and of the pack, the remaining capacity in % and mAh, and the verdict:

- `PACK READY`: more than *battery low* is left. The bar beside it counts down to the flight page.
- `BATTERY LOW`: the pack is at or below *battery low* (yellow) or *battery critical* (red). There is no countdown, but arming still opens the flight page (not with Ghost and FrSky, which do not report arming).

### Flight

<p align="center">
  <img src="img/widget-tile-annotated.png" width="640" alt="Flight page with every value labelled">
</p>

| Value | Meaning |
|---|---|
| Name and `#N` | The pack you fly, `#1+2` for two in parallel. |
| Big percentage | What is left of the pack, counting how full it was when plugged in and its wear. |
| Bar | The same as a bar, with a yellow mark at *battery low* and a red one at *battery critical*. |
| `TIMER` | Timer 1 of the model. Red with a minus sign once a countdown has run out, hidden while the timer is off. |
| `TIME LEFT` | Instead of the timer when **Flight time** is set to `Remaining Timer`, see below. |
| `PACK`, `PER CELL` | Voltage of the pack and per cell, right now. |
| `LEFT` | What is left in mAh, from 10000 mAh in Ah. |
| `CURRENT` | Current draw. |

The big percentage and the bar are green, yellow or red. The small values stay in the text color and turn yellow or red only when they pass a limit: `LEFT` with the percentage, the voltages by the chemistry of the battery. A missing value shows `--`. Small zones leave out the less important rows, the percentage always stays.

**Time left** is the time until *battery critical*, not until the pack is empty. It follows your average current over about the last minute of flying. It shows `calc..` for the first 30 s of flying and `--:--` when the model reports no current.

### Post-flight

<p align="center">
  <img src="img/widget-end.png" width="340" alt="Post-flight page with used capacity, cycles, charge, last cell voltage and maximum current">
</p>

Used capacity, the pack's cycles including this flight, the charge at the start and at the end, the last voltage per cell and the highest current. On narrow zones the labels are shorter, on short ones the last rows are left out.

### When the link drops in flight

If the link is lost while the model is **armed**, the post-flight page appears and the flight is saved. When the link is back within 30 s, the same flight goes on: no new pack selection, no second cycle, no warning you already heard. Without the flight mode sensor `FM` (with Ghost and FrSky) Lipo Nanny cannot tell a lost link from an unplugged battery, so every loss ends the flight and a new one starts with the link. If the pack stayed plugged in, the capacity used so far is then counted twice and the percentage is far too low. With several matching packs you choose yours again, with the throttle fully down.

## Choosing the pack

Lipo Nanny compares the voltage with the packs assigned to the model. If exactly one fits, it takes that one. Otherwise it asks, right in the widget:

<p align="center">
  <img src="img/select-pack.png" width="340" alt="SELECT PACK with a list of four packs, the second one is being confirmed and its row fills up">
</p>

- **Elevator** fully up or down moves the cursor, held it keeps moving.
- **Aileron** fully right for 1 s confirms. The row fills up while you hold, letting go cancels.
- The number in brackets is the pack's cycle count.
- If no pack fits the voltage, all packs with the model's cell count are listed.
- Models with **parallel packs** ask twice, `SELECT PACK SLOT 1` and `SELECT PACK SLOT 2`. The second pack is always of the same battery, and if only one is left it is taken for you.

In flight the sticks steer the model, so the selection is **locked while armed**. If the radio does not know whether the model is armed (no `FM` sensor), the selection only works with the throttle fully down.

Armed without choosing? The widget shows `No battery selected` and there are **no battery warnings** on this flight. Land and disarm, and the selection is back.

## Announcements

Each one comes once per flight.

| Warning | When | File | Vibration |
|---|---|---|---|
| **Battery low** | 30 % left | `warn.wav` | one pulse |
| **Battery critical** | 20 % left | `crit.wav` | two pulses |
| **Battery not charged** | The pack is already at or below *battery low* when you plug it in. | `charge.wav` | one pulse |
| **No battery selected** | You arm without a chosen pack. | `nopack.wav` | one pulse |

- After *battery not charged*, only thresholds the pack had not reached yet are still announced.
- Change the thresholds for all batteries on Flight Bag's **Warnings** page, or for one battery on its own page.
- Choose the sound per warning on the **Alerts** page: the supplied one, your own or `Off`. For your own, copy a `.wav` file to `/SOUNDS/en/SCRIPTS/LIPONY/`. If it goes missing, the supplied sound plays.
- **Sounds** `Off` silences all announcements at once.
- While Flight Bag or another tool is open, there are **no warnings**: EdgeTX 2.12 and newer pause every widget until you close it.
- **Vibration** is off by default. It works without sound too.
- Every warning lights up a dimmed display.

## Cycles, statistics and wear

- A flight counts as a **cycle** when it used more than 10 % of the pack. Two packs in parallel share the used capacity equally.
- Every flight adds to the pack's **statistics**, also a short one: total mAh and lowest voltage per cell. The date of the **last use** only changes when the flight counts as a cycle. You find them in Flight Bag under **Batteries → Statistics**.
- They are saved when you unplug the battery. Wait for the post-flight page and a second or two before you switch off the radio.
- As a pack ages, set its **Wear** under **Batteries → Packs**. Lipo Nanny then reckons with less capacity, and all warnings come earlier.

## Good to know

- Lipo Nanny relies on the current measured by the flight controller. If the used mAh do not match what your charger puts back in, calibrate the current sensor.
- The announcements are a backup. Land when the model feels weak, whatever the percentage says.

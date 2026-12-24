# Troubleshooting

The widget names most problems itself. Find the message below, or the symptom further down.

## Messages on the widget

| Message | Meaning and fix |
|---|---|
| `No Battery connected` | Not an error: no link to the model. If the model is powered, check the receiver and its telemetry. |
| `Calculating` | Not an error: the voltage settles for 3 s after connecting. |
| `USB connected` | The flight controller runs from USB without a battery. If a battery **is** plugged in, the flight controller sends 0 V: check its battery monitor. |
| `Configuration error` / `Please check Tool Flight Bag` | The setup is incomplete, see the next table. |
| `No battery selected` / `No battery warnings` | You armed without choosing a pack. Disarm and choose one. |
| `Core missing` / `Reinstall Lipo Nanny` | `/SCRIPTS/LIPONY/core.lua` is missing. Copy the folders to the SD card again and restart the radio. |
| `Widget error` / `Restart radio` | An internal fault stopped the widget. Restart the radio. If it comes back, please [open an issue](../../../issues). |
| small `Widget error` in the corner | Only the drawing failed, the warnings keep running. Please [open an issue](../../../issues). |

## Messages in Flight Bag

Open **SYS → Tools → Apps → Flight Bag** and tap the Lipo Nanny icon. The popup says what is wrong:

| Message | Fix |
|---|---|
| `No settings file yet` | Press **Create**. |
| `Settings file damaged` | Put back a backup of `/SCRIPTS/LIPONY/config.lua`, or press **Recreate** to start over. That erases all batteries and statistics. |
| `Model not set up` | Add the active model under **Models**. |
| `No batteries assigned to this model` | Assign at least one battery on the model's battery page. |
| `No assigned battery has N cells` | Correct the model's **Cells**, or assign a battery with that cell count. |
| `Missing sensors: …` / `Check sensors config` | Power the model and run **Discover new sensors** on its telemetry page. If the names differ, choose the right ones under **Models → Sensors**. |

## Sound and vibration

**No announcement**

- On the **Alerts** page, **Sounds** and the sound of the warning must not be `Off`. **Play** tests a sound.
- The widget must be on one of the model's screens.
- Check that the `.wav` files are in `/SOUNDS/en/SCRIPTS/LIPONY/`, and the volume of the radio.

**Every announcement plays twice**

The widget is on two screens, or Flight Wingman runs on the same model. Keep one of them. Flights are also counted twice otherwise.

**No vibration**

It is off by default, switch on **Vibration** on the **Alerts** page. The radio needs a vibration motor.

## Wrong values

**The percentage is too low right after plugging in**

The voltage was measured under load. Keep the throttle down until `Calculating` is gone. Also check that you chose the right pack and that its chemistry is correct.

**The percentage never drops**

The flight controller has no working current sensor and reports 0 mAh. Set it up there, Lipo Nanny cannot warn without it.

**The percentage does not match the charger**

Calibrate the current sensor in the flight controller. For an old pack, set its **Wear**.

**`BATTERY LOW` at 0 % right after plugging in with FrSky**

The voltage sensor is still `RxBt`, which is the receiver's own supply with FrSky. See [Compatibility](compatibility.md#frsky-access-only).

**`TIME LEFT` stays at `--:--`**

The model reports no current, or always 0 A.

**A flight ends in the air**

Without the flight mode sensor `FM`, every link loss of more than 1.5 s counts as unplugged. Run **Discover new sensors** while the model is on. Ghost and FrSky do not send it.

## The widget is not in the list

- `/WIDGETS/LIPONY/main.lua` must be on the card, and the radio restarted.
- It needs a color display and EdgeTX 2.11 or newer.

Still stuck? Please [open an issue](../../../issues) with your radio, the EdgeTX version and what the widget shows.

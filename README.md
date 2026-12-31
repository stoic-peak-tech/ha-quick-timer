# Quick Timer for Home Assistant

A SmartThings-style one-off auto-off timer for a light, fan or switch, with a default fallback so nothing stays on forever.

- Pick **10 minutes, 30 minutes, 60 minutes or 2 hours** from a dropdown, or **Stay on**, or enter any **custom time** in the timer popup.
- If you turn the device on and pick nothing, a **default timer** (10 minutes out of the box, editable) shuts it off.
- Turning the device off by any means (wall switch, voice, app) cancels the timer.
- Everything uses built-in Home Assistant pieces: a timer, a number, a dropdown, one script and three automations. No custom integrations or cards.

## What is in this repo

| File | What it is |
| --- | --- |
| `package/quick_timer_example_light.yaml` | Helpers, script and automations for one device |
| `dashboard/quick_timer_card.yaml` | Single timer tile: tap for the dropdown, hold for a custom time |

## Install

1. Enable packages if you have not (`homeassistant: packages: !include_dir_named packages` in `configuration.yaml`) and copy the package file into your `packages` folder.
2. In the file, replace `light.CHANGE_ME` with your device. Optionally replace `example_light` with your own device slug everywhere.
3. Check configuration, restart Home Assistant, then set the default minutes once on `input_number.<slug>_default_minutes` (it starts at 1).
4. Paste the card from `dashboard/quick_timer_card.yaml` into a dashboard section, using your slug.

You can also create the same pieces in the UI (Settings, Devices & services, Helpers, and the Automations and Scripts pages). The YAML shows exactly what to enter.

## How it behaves

| You do | Result |
| --- | --- |
| Turn the device on, pick nothing | Default timer starts; device turns off when it ends |
| Pick 10 / 30 / 60 minutes or 2 hours | Timer starts at that length; device turns on if it was off |
| Hold the tile, enter a time, tap Set | Timer starts at that length; device turns on if it was off |
| Pick Stay on | Timer is cancelled; device stays on until you turn it off |
| Turn the device off | Timer is cancelled |
| Change brightness on a device that is already on | Nothing restarts |

Picking a time does not change the default. To change the default, edit the minutes number.

## Notes

- Needs Home Assistant 2026.5 or newer for the `timer.finished` trigger; the package file shows the older event-trigger form.
- The timer helper has restore turned on, so a pending shut-off should survive a restart. This was not tested.
- Tested with a Z-Wave dimmer: a 1-minute run, default fallback, dropdown pick, Stay on, and cancel on turn-off all behaved as described.
- The dropdown is a one-shot menu: it returns to "Choose timer" after each pick. The tile shows the remaining time; tapping it opens the dropdown and holding it opens the timer popup for a custom time.
- One set of helpers per device. For a reusable version that works for many devices, see the [Quick Timer blueprint](https://github.com/stoic-peak-tech/ha-quick-timer-blueprint).

## Support

Quick Timer is free. If it saved you some time, you can [buy me a coffee](https://buy.stripe.com/eVq28t1T5bptaxW9NR87K00).

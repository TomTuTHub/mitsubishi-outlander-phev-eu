# TomTuT Mitsubishi Outlander PHEV EU

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://github.com/hacs/integration)
[![HA Version](https://img.shields.io/badge/Home%20Assistant-2024.11.0%2B-blue)](https://www.home-assistant.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Home Assistant custom integration for **Mitsubishi Connect EU** (GOA platform) — monitor and control your Mitsubishi PHEV or EV directly from Home Assistant.

> 📖 **Full setup guide, configuration & dashboard walkthrough (German):**
> **[https://www.tomtut.de/homeassistant-mitsubishi-outlander-phev-2025/](https://www.tomtut.de/homeassistant-mitsubishi-outlander-phev-2025/)**

> **Disclaimer:** This is an unofficial community project. It is not affiliated with, endorsed by, or supported by Mitsubishi Motors or any of its subsidiaries. Use at your own risk.

> **Current version: 1.1.2**
>
> Mitsubishi switched off the old login method (OAuth password grant) for Europe on
> 10 Nov 2026; older versions fail with "Invalid credentials" although your password is
> correct. Region Europe now logs in the same way as the official app 3.2.0. Region Japan
> keeps the old login (it still works there) and switches once to the new login on its own
> if Mitsubishi rejects the old one with `unauthorized_client`. Avoid repeated attempts:
> Mitsubishi locks the account for 30 minutes after 5 failed logins within 5 minutes.

---

## Features

- **Battery & Charging** — State of charge, EV range, fuel range, total range, charging status, remaining charge time
- **Remote Commands** — Start charging, start/stop climate remotely
- **Climate Control** — Target temperature sensor, AC on/off switch
- **Tire Pressure** — All four wheels in Bar (front-left, front-right, rear-left, rear-right)
- **Door & Lock Status** — Doors locked binary sensor
- **GPS Tracking** — Vehicle location as HA device tracker
- **Trip & Charge History** — Last trip distance/duration, last charge energy/duration
- **Warnings** — Engine oil warning, MIL warning, brake warning
- **Buttons** — Horn, flash lights, force-refresh vehicle status
- **Additional Sensors** — Odometer, speed, firmware version, charging base cost

---

## Requirements

- Home Assistant 2024.11.0 or newer
- [HACS](https://hacs.xyz/) installed
- Mitsubishi Connect EU account (the GOA-based app, used in Europe)

---

## Regions

When adding the integration you choose a **region**. **Europe** is the default and works exactly as before (existing entries keep running without any change). **Japan / Thailand** is experimental. Entries created with the removed variants 2 or 3 run as the single remaining variant.

---

## Installation

### Via HACS (recommended)

This integration is not in the HACS default store yet. Add it to HACS as a custom repository:

1. Open HACS in Home Assistant
2. Open the menu (⋮, top right) → **Custom repositories**
3. Repository: `https://github.com/TomTuTHub/mitsubishi-outlander-phev-eu`, type: **Integration** → **Add**
4. Search for **TomTuT Mitsubishi Outlander PHEV EU** and click **Download**
5. Restart Home Assistant
6. Go to **Settings → Devices & Services → Add Integration** → search for **Mitsubishi Connect EU**

### Manual Installation

1. Download or clone this repository
2. Copy `custom_components/mitsubishi_outlander_phev_eu/` into your HA `config/custom_components/` directory
3. Restart Home Assistant
4. Add the integration via **Settings → Devices & Services**

---

## Configuration

During setup you will be prompted for:

| Field | Description |
|---|---|
| **Username** | Your Mitsubishi Connect EU email address |
| **Password** | Your Mitsubishi Connect EU password |
| **PIN** | 4-digit PIN from the Mitsubishi Connect app |
| **Update interval** | Polling interval in minutes (default: 15, minimum: 5) |
| **Wake the car on every update** | Settings only, default on. Off = the car is not woken by polling (saves the 12 V battery, does not disturb the official app); data is as old as the car's last report. Only if there is no data at all after a start or reload, the car is woken once. The *Update status* button still wakes the car. |

After setup, one device per vehicle (VIN) will be created automatically.

Credentials and the update interval can be changed at any time via **Settings → Devices & Services → TomTuT Mitsubishi Outlander PHEV EU → ⚙️ Reconfigure**. Password and PIN are never pre-filled; leave them empty to keep the current values.

---

## Entity Overview

### Sensors

| Entity | Unit | Description |
|---|---|---|
| Battery Level | % | High-voltage battery state of charge |
| EV Range | km | Estimated electric range |
| Fuel Range | km | Estimated fuel range |
| Total Range | km | Combined EV + fuel range |
| Charging Remaining Time | min | Minutes until charging complete |
| Odometer | km | Total distance driven |
| Speed | km/h | Current vehicle speed *(disabled by default)* |
| Target Temperature | °C | Climate pre-conditioning target temperature |
| Tire Pressure FL/FR/RL/RR | bar | Tire pressure per wheel |
| Charging Base Cost | ct/kWh | Energy cost rate *(disabled by default)* |
| Firmware Version | — | Vehicle firmware version string |
| Last Trip Distance | km | Distance of the last completed trip |
| Last Trip Duration | min | Duration of the last completed trip |
| Last Charge Energy | kWh | Energy added during last charge session |
| Last Charge Duration | min | Duration of last charge session |
| Connection *(diagnostic)* | — | Session state: ok, session lost, waiting for re-login, vehicle not responding, login failed, network error. Attributes: last re-login, next possible re-login, re-login count |

### Binary Sensors

| Entity | Description |
|---|---|
| Charging | Is the vehicle currently charging? |
| Plugged In | Is the charge cable connected? |
| Doors Locked | Are all doors locked? |
| Engine On | Is the engine running? |
| AC On | Is the climate system active? *(disabled by default)* |
| Brake Warning | Brake system warning light |
| Engine Oil Warning | Engine oil warning light |
| MIL Warning | Malfunction indicator light (Check Engine) |

### Switches

| Entity | Description |
|---|---|
| Climate | Start / stop remote climate pre-conditioning |

### Buttons

| Entity | Description |
|---|---|
| Start Charging | Start charging remotely (there is no remote stop, see below) |
| Horn | Trigger the horn remotely |
| Lights | Flash the lights remotely |
| Refresh | Force an immediate vehicle status update |

### Other

| Platform | Entity | Description |
|---|---|---|
| Lock | Door Lock | Lock/unlock doors remotely |
| Device Tracker | Location | GPS position of the vehicle |
| Climate | Climate | HVAC pre-conditioning control |

---

## Important Notes

- **Update interval:** The integration polls the Mitsubishi API every 15 minutes by default (minimum: 5 min). The API reflects the last known vehicle state — not always real-time. Polling too frequently may wake the vehicle unnecessarily.
- **Remote commands:** After sending a remote command (e.g. start charging), there is a short delay before the vehicle status reflects the change. The integration waits ~15 seconds before refreshing.
- **Tire pressure:** The API provides tire pressure in kPa. This integration converts and displays it in Bar. Home Assistant's auto-conversion to kPa is suppressed.
- **PIN is required:** Remote commands (lock/unlock, horn, lights, climate, charging) require the 4-digit PIN. Without a valid PIN, these commands will fail.
- **One session per account:** Mitsubishi allows only one login per account. If you open the official app, the integration is logged out. It then logs in again **once** automatically and waits at least 10 minutes before it would do so again (every login kicks the app out again). The *Connection* diagnostic sensor shows what happened. If the vehicle itself does not answer while the session is fine, that is reported separately.

### Charging: start only

As of 09/2026 Mitsubishi Connect EU offers **no remote charge stop** — neither via the
API (cloud error `950400`, verified while the car was charging) nor in the official app
(the "Start charging" button simply greys out while charging). Charging ends by
**unplugging** the cable or when the **battery is full**.

That is why charging is exposed as a **button** ("Start Charging"), not as a switch: a
switch whose off position can never work would be a lie. The current state is available
as the **`Charging` binary sensor**. To interrupt charging on demand, switch your
**wallbox** via its Home Assistant integration, or set a **charge timer** in the
Mitsubishi Connect app.

If the cloud rejects a remote command — for any reason, not just charging — Home
Assistant raises an error naming the command and Mitsubishi's error code, instead of
silently doing nothing (since v1.0.5).

> ⚠️ **Breaking change in v1.0.5**
>
> The charging **switch** (`switch.<name>_ladevorgang` / `switch.<name>_charging`) has
> been **removed** — the cloud cannot stop a charge (see the finding above), so
> its off position never worked. It is replaced by:
>
> - **`button.<name>_laden_starten`** / `button.<name>_start_charging` — starts charging
> - **`binary_sensor.<name>_ladevorgang`** / `binary_sensor.<name>_charging` — charging state
>
> The old switch entity is removed from the entity registry automatically on upgrade.
> **Automations, scripts and dashboards that call the switch must be updated**: replace
> `switch.turn_on` with `button.press`, and read the state from the binary sensor.

> ℹ️ **No schedule entities in this integration — by design.**
>
> Charge and climate schedule control via the Mitsubishi API is unreliable and caused persistent errors. This integration intentionally does not implement schedule polling or schedule control.
>
> If you want time-based automation: use **Home Assistant automations** (trigger on time, call the climate switch or the charging button) — or use the **Mitsubishi Connect app** directly.

### Debug log

If something does not work, switch on the debug log in `configuration.yaml`, restart Home Assistant and look at **Settings > System > Logs**:

```yaml
logger:
  default: warning
  logs:
    custom_components.mitsubishi_outlander_phev_eu: debug
```

Every request is logged with method, endpoint name, region, HTTP status and duration in ms. Tokens, passwords and the PIN are never logged. Endpoints that fail or time out only produce a warning (with endpoint, region and status or timeout); the matching entities show as unavailable and the rest keeps working. Only a failed login or an empty vehicle list stops the setup.

---

## Companion Card

For a ready-made dashboard card that displays all key vehicle data at a glance, check out the **[TomTuT Mitsubishi Outlander Card](https://github.com/TomTuTHub/mitsubishi-outlander-card)** — battery, range, charging status, GPS address, lock state, climate control and remote commands in one compact Lovelace card.

---

## Support & Issues

Please report bugs and feature requests at:
[https://github.com/TomTuTHub/mitsubishi-outlander-phev-eu/issues](https://github.com/TomTuTHub/mitsubishi-outlander-phev-eu/issues)

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

## About the Author

I am a trained IT specialist for system integration with many years of experience in IT. Back in the day it was MCSE — today it's vibe coding. This integration was built with the help of Claude and ChatGPT. Without AI assistance I never could have pulled this off on the side — it would have taken me months. The code has been reviewed and tested by me and runs in my own production setup.

---

Das war TomTuT, bleib hart am Gas.

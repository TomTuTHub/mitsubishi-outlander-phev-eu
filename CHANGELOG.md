# Changelog

## 1.1.2

Maintenance release. The integration code is unchanged from 1.1.0. 1.1.1 was not released, its changes are part of this version.

- README: installation via HACS now describes the custom repository way. The integration is not in the HACS default store yet.
- README: minimum Home Assistant version corrected to 2024.11.0, the same as in `hacs.json`. The integration needs it since 1.0.9.
- The validation workflow no longer runs on a daily schedule, only on push and pull request.

## 1.1.1

Maintenance release. The integration code is unchanged from 1.1.0.

- Removed two duplicate brand images: `dark_logo.png` and `dark_logo@2x.png` were byte-identical to `dark_icon.png` and `dark_icon@2x.png`. hassfest only reports such duplicates as a warning; the HACS check for new default repositories fails on that warning.
- README: shows the current version instead of the old update notice (1.0.8 / 1.1.0b6).

## 1.1.0

First stable release of the 1.1 line (built from 1.1.0b11, which replaces the 1.0.x line).

- The integration no longer identifies itself to Mitsubishi as "homeassistant" (Mitsubishi started rejecting those logins on 17 Nov 2026); no X-Device header is sent.
- One version for Europe and Japan: choose the region in the config flow.
- Remote commands now work like the official app 3.2.0: the vehicle is woken first, every command gets a fresh PIN proof (server nonce + pinHash), and the request body matches the app (target temperature, unit, climate settings).
- Real result: the integration follows each command's requestId and reports success / no response / rejected in the `last_command` attribute. No automatic retries.
- New service `request_status`: one read-only status query for a requestId.
- Diagnostic switch "Motor remote" (startEngine) is disabled by default and meant for diagnosis only; on the PHEV it may start the petrol engine.
- Session-loss fix (from 1.1.0b8): re-login at most every 10 minutes (backoff), plus a connection sensor.

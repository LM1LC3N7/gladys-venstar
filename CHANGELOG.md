# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-09

### Changed

- Trademark notice for Venstar (docs only, no logo on the cover)

## [0.1.3] - 2026-12-04

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-11-03

### Fixed

- Adding a thermostat failed with "HTTP 422 … t_device_feature.min cannot be
  null": the fan list (`text`/`select`) had no `min` and `max`, which Gladys
  requires, so Gladys refused the whole device. It now has 0 and 0, like the
  other text/select integrations, and a test checks every feature of every
  device the module can build against the Gladys model. Gladys saves a device
  in one transaction, so nothing of the refused thermostat was kept: update,
  then add it again from the Discovery tab.

### Changed

- Integration SDK 0.16 (`^0.16.0`). The device sets `should_poll: false` and
  no `poll_frequency`, so Gladys 5.3 does not poll it. The test script stops a
  stuck test after 60 s (`node --test --test-timeout=60000`).

## [0.1.1] - 2026-10-23

### Added

- Venstar ColorTouch and Explorer thermostats over their documented local API
  (HTTP, or HTTPS with Digest authentication): one Gladys device with the room
  temperature, humidity, outdoor temperature, heating and cooling setpoints,
  mode, fan, fan running, operating state, status and alerts (air filter).
- Commands off by default ("Allow the commands"): decided on a fresh read, the
  option checked again right before the write, confirmed only by a read back,
  "sent, without confirmation" otherwise; setpoints bounded (heating 5-30 °C,
  cooling 16-35 °C, and the thermostat's limits), refused outside; a setpoint
  or mode command refused while a previous setpoint command is not confirmed
  (never written over by the old value); the stop (mode off, behind the same
  option) never blocked once allowed, possible right after a restart, written
  again when a start sent before it answered after it or was never confirmed.
- Identity: model, type and name checked at every read and command; a name
  missing at the first read is completed later, commands refused until then.
- HTTPS: the certificate pinned at the first connection (kept in `/data`
  before the password leaves), checked before every request; a new
  certificate or another thermostat at the address accepted only by "Accept
  the change" in two clicks.
- Digest: a 401 on a reused (single-use or expired) nonce answered once with
  the new challenge; only a refused answer to a fresh challenge counts as
  refused credentials: reads stopped, never retried by themselves (a salted
  fingerprint of the refused pair in `/data`). Any character in the password.
- A PIN refused is not sent again until it changes, even while the container
  was stopped (a marker and one hex character of a salted hash in `/data`, no
  fingerprint); HTTP 429 / 5xx pause every read (1 min to 6 h).
- The secret fields (password, PIN) have no default in the manifest, as the
  store requires.
- The 90 s watch after a stop ends when the commands are turned off, or when
  the thermostat accepts a newer start.
- Reads never sooner than the interval (the last attempt kept in `/data`),
  bounded answers, 300 states per minute at most, transport badge, "Test the
  connection" button.
- Documentation in English and French, third-party notices for
  venstarcolortouch (MIT).

[Unreleased]: https://github.com/LM1LC3N7/gladys-venstar/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-venstar/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-venstar/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-venstar/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-venstar/releases/tag/v0.1.1

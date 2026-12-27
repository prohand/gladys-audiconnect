# Changelog

All notable changes to this integration are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[semantic versioning](https://semver.org/), bumped by the Release workflow.

Describe each change under `## [Unreleased]` as you make it. The Release workflow moves that
section under the version it ships, and the section becomes the notes of the version's GitHub
Release.

## [Unreleased]

## [0.1.5] - 2026-12-27

### Fixed

- Memory growth: the date formatters are now reused instead of being created again for every date, which could fill the memory of the container over time.

## [0.1.4] - 2026-12-22

- Maintenance release, no functional change.

## [0.1.3] - 2026-11-16

- Maintenance release, no functional change.

## [0.1.2] - 2026-11-16

- Update `@gladysassistant/integration-sdk` to 0.16.1 (security update).

## [0.1.1] - 2026-11-16

- Maintenance release, no functional change.

## [0.1.0] - 2026-10-25

### Added

- The integration sits on the new **Vehicles** shelf of the Gladys catalog (with Energy and
  Security; Climate makes room), and declares search keywords (e-tron models, electric car,
  plug-in hybrid, EV charging…).

### Changed

- **Gladys 5.3.0 or later is now required** (the catalog keywords are a Gladys 5.3 manifest
  field).
- Gladys integration SDK 0.16.
- The pull-request CI runs the store checks without the image check, and the Release workflow
  runs the full store check once the image is published.

## [0.0.3] - 2026-10-23

- Maintenance release, no functional change.

## [0.0.2] - 2026-10-19

- Maintenance release, no functional change.

## [0.0.1] - 2026-10-19

### Added

- First version of the Audi Connect integration, built on the official Gladys integration
  template (SDK 0.15, Gladys 5.1 or later).
- One Gladys device per car of the myAudi account: mileage, range, battery and fuel level,
  charging (state, power, plug, target level), climate, locks, doors, windows, outside
  temperature, position and next service.
- Commands: start and stop charging, set the target charge level, start and stop the climate
  (with its target temperature), lock and unlock (with the S-PIN).
- Scene triggers: charging state changed, lock state changed, a remote command failed.
- Scene actions: start the climate, stop the climate, refresh a car (its values as outputs).
- "Audi car" dashboard widget: battery, range, mileage, locks, openings, charging, climate,
  refresh and climate buttons, and a map link.
- Configuration actions: "Test the connection" and "Refresh now".
- English, French, German and Spanish for every text (configuration screen, messages, widget,
  scenes and documentation).
- CI (Prettier, ESLint, tests on Node 22 and 24, store checks and Docker build on pull
  requests), Release, image build and GitHub release workflows, Dependabot.
- `SECURITY.md`, `CHANGELOG.md` and `CLAUDE.md`.

[Unreleased]: https://github.com/prohand/gladys-audiconnect/compare/v0.1.5...HEAD
[0.1.5]: https://github.com/prohand/gladys-audiconnect/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/prohand/gladys-audiconnect/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/prohand/gladys-audiconnect/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/prohand/gladys-audiconnect/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/prohand/gladys-audiconnect/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/prohand/gladys-audiconnect/compare/v0.0.3...v0.1.0
[0.0.3]: https://github.com/prohand/gladys-audiconnect/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/prohand/gladys-audiconnect/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/prohand/gladys-audiconnect/releases/tag/v0.0.1

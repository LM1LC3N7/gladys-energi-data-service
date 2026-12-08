# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-08

### Changed

- Cover: the official logo of Energi Data Service (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-12

### Added

- The "Energi Data Service (Denmark)" contract template (delegated pricing):
  the hourly household tariff of the grid company (DataHub), Energinet's
  transmission and system tariffs, the elafgift and optionally the DK1/DK2
  15-minute spot price with the supplier's markup, VAT 25 % included.
- One device per contract: the price of a kWh now.
- Tariffs read from Energi Data Service when a contract needs them and again
  once a day, spot prices of today and tomorrow, one request a minute at
  most, pauses on 429/5xx kept across restarts.
- A Test button: company, date of the tariffs, parts of the price now.
- Several household codes are used without a charge code only when they agree
  over every period held; spot days read for the history are kept.
- Declared for Denmark only in the store (`countries: ["DK"]`, Gladys 5.3.0 or later).

[Unreleased]: https://github.com/LM1LC3N7/gladys-energi-data-service/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-energi-data-service/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-energi-data-service/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-energi-data-service/releases/tag/v0.1.1

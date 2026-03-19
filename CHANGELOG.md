# Changelog

All notable changes to the HREx specification are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).  
HREx uses [Semantic Versioning](https://semver.org/): `MAJOR.MINOR.PATCH`.

---

## [Unreleased]

Changes planned or under RFC discussion for the next release.

- Formal JSON Schema (`HREX_schema.json`) publication.
- Evaluation of `ReferenceConfirmations` support in `MyReferences` (RFC pending).
- Formal enumeration of `ModeID` values with extension mechanism.

---

## [0.2] — Initial public draft

### Added

- Root structure: `HamRadioExchange` with `CreationDate`, `LoggingApplication`, `LoggingApplicationVersion`, `ProtocolVersion`, `Notes`, `QSOList`.
- `QSO` structure with primary key fields: `Callsign`, `Band`, `Mode`, `DateTime`.
- `Mode` sub-structure with `ModeID`, `ADIFMode`, `ADIFSubMode`, `EmissionType`.
- `Contest` sub-structure with `ContestId`, `Sent`, `Received`.
- `StationInfo` sub-structure (used for `MyStationInfo`, `CounterpartInfo`, `SecondaryCounterpartInfo`) with `OperatorCallsign`, `OwnerOperatorCallsign`, `Name`, `Email`, `WebSite`, `Country`, `LocationData`, `ExchangeConfirmations`, `Groups`.
- `Country` sub-structure with `CountryName`, `DXCC`, `Continent`, `ItuZone`, `CqZone`, `Prefix`.
- `LocationData` sub-structure with full postal address, decimal `Latitude`/`Longitude`/`Altitude`, `GridSquare`, `QTH`.
- `Groups` sub-structure with repeatable `Group` elements (`GroupName`, `Code`, `SubCode`) for club/association membership.
- `WorkingConditions` sub-structure covering solar indices, antenna data, propagation mode, meteor scatter parameters, satellite data, power, distance.
- `Confirmations` sub-structure with per-type `Confirmation` elements tracking `Sent` and `Received` status independently for QSL, LoTW, eQSL, ClubLog, HRDLog, QRZ.com, HamQTH, Ham365.
- `CounterpartReferences` and `MyReferences` sub-structures for award reference tracking with `AwardCode`, `ReferenceCode`, `Score`, `BonusScore`, `Alias`, endorsement lists.
- `ReferenceConfirmations` within `CounterpartReferences` with `EligibleEndorsements`, `SubmittedEndorsements`, `GrantedEndorsements` per confirmation type.
- SWL support via `SecondaryCallsign` and `SecondaryCounterpartInfo`.
- XML Schema (`HREX.xsd`) for formal validation.
- JSON format (`.hrej`) defined as semantically equivalent secondary format.
- Enumerated value sets: Bands, Continents, Exchange Confirmation Types, Propagation Modes, Antenna Path, Emission Types, Sent Status, Received Status, Award Codes (70+ awards).
- ADIF compatibility mapping guidelines.
- RFC process document (`RFC_PROCESS.md`).

### Known issues in 0.2

- `MyReferences` does not include `ReferenceConfirmations` (unlike `CounterpartReferences`). To be evaluated for 0.3.
- `ModeID` is a free-text string; no normative list defined yet.
- JSON Schema not yet published.

---

## [0.1] — Internal draft

Internal working draft. Not publicly released.

---

[Unreleased]: https://github.com/hrex-protocol/hrex-standard/compare/v0.2...HEAD
[0.2]: https://github.com/hrex-protocol/hrex-standard/releases/tag/v0.2

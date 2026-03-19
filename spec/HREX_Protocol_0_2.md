# Ham Radio Exchange Protocol (HREx)
### Specification — Version 0.2

---

> **HREx is a FREE OPEN FORMAT originally created by Daniele Pistollato IW3HMH.**  
> The standard definition team is open to interested contributors.  
> **HREx is not, in any form, affiliated with the ADIF group.**

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Design Goals](#2-design-goals)
3. [File Formats](#3-file-formats)
   - 3.1 [XML Format (.hrex)](#31-xml-format-hrex)
   - 3.2 [JSON Format (.hrej)](#32-json-format-hrej)
   - 3.3 [Format Equivalence](#33-format-equivalence)
4. [Data Types](#4-data-types)
5. [Structure Conventions](#5-structure-conventions)
6. [Root Structure](#6-root-structure)
7. [QSO Structure](#7-qso-structure)
8. [Sub-structures](#8-sub-structures)
   - 8.1 [MODE](#81-mode)
   - 8.2 [CONTEST](#82-contest)
   - 8.3 [STATION INFO](#83-station-info)
   - 8.4 [COUNTRY](#84-country)
   - 8.5 [LOCATION](#85-location)
   - 8.6 [GROUPS](#86-groups)
   - 8.7 [WORKING CONDITIONS](#87-working-conditions)
   - 8.8 [CONFIRMATIONS](#88-confirmations)
   - 8.9 [REFERENCES](#89-references)
   - 8.10 [REF CONFIRMATION](#810-ref-confirmation)
9. [Enumerated Values](#9-enumerated-values)
   - 9.1 [Bands](#91-bands)
   - 9.2 [Continents](#92-continents)
   - 9.3 [Exchange Confirmation Types](#93-exchange-confirmation-types)
   - 9.4 [Propagation Modes](#94-propagation-modes)
   - 9.5 [Antenna Path](#95-antenna-path)
   - 9.6 [Emission Types](#96-emission-types)
   - 9.7 [Sent Status](#97-sent-status)
   - 9.8 [Received Status](#98-received-status)
   - 9.9 [Award Codes](#99-award-codes)
10. [ADIF Compatibility](#10-adif-compatibility)
11. [Versioning Policy](#11-versioning-policy)
12. [Known Issues in This Version](#12-known-issues-in-this-version)

---

## 1. Introduction

**HAM RADIO EXCHANGE PROTOCOL (HREx)** is a structured, hierarchical data exchange protocol designed to transfer information about amateur radio contacts (QSOs) between different applications and systems.

HREx extends the concepts introduced by the ADIF protocol, which is not structurally extensible without adding new flat fields. The hierarchical design of HREx allows adding new functionality in a backward-compatible way without requiring structural changes to the root schema.

HREx supports both standard two-way amateur radio contacts and SWL (Short Wave Listening) logging, where the logging station observes a contact between two other stations.

Where applicable, HREx reuses value definitions from the ADIF standard ([www.adif.org](http://www.adif.org)) to maximise compatibility with existing tools and databases.

---

## 2. Design Goals

- **Hierarchical structure** — related data is grouped semantically (station info, working conditions, confirmations, references), unlike the flat field list of ADIF.
- **Formal validation** — an XSD schema is provided for XML; a JSON Schema is provided for JSON.
- **Multi-confirmation support** — each QSO can carry independent confirmation status for QSL, LoTW, eQSL, ClubLog, and other services simultaneously.
- **Generic award/reference tracking** — a single `References` structure handles any award program (SOTA, POTA, WWFF, DXCC, etc.) with endorsement tracking.
- **SWL native support** — first-class support for listening logs via `SecondaryCallsign` and `SecondaryCounterpartInfo`.
- **Group/association membership** — a generic `Groups` structure tracks club memberships (SKCC, CWOPS, FISTS, etc.) without award-specific fields.
- **Dual format** — XML is the canonical format; JSON is a fully equivalent alternative for API and web use cases.
- **ADIF interoperability** — Mode includes ADIF mapping fields to ease conversion.

---

## 3. File Formats

### 3.1 XML Format (.hrex)

XML is the **primary and canonical format** for HREx. An XSD schema (`HREX.xsd`) is provided for formal validation.

- File extension: `.hrex`
- Encoding: UTF-8
- Root element: `<HamRadioExchange>`

An application claiming HREx support **MUST** be able to import and export `.hrex` XML files.

**Example minimal XML:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<HamRadioExchange>
  <CreationDate>2024-01-15T10:00:00Z</CreationDate>
  <LoggingApplication>MyLogger</LoggingApplication>
  <LoggingApplicationVersion>1.0</LoggingApplicationVersion>
  <ProtocolVersion>0.2</ProtocolVersion>
  <QSOList>
    <QSO>
      <Callsign>IW1QLH</Callsign>
      <Band>20m</Band>
      <Mode>
        <ModeID>USB</ModeID>
      </Mode>
      <DateTime>2024-01-15T09:30:00Z</DateTime>
    </QSO>
  </QSOList>
</HamRadioExchange>
```

### 3.2 JSON Format (.hrej)

JSON is the **secondary format**, semantically equivalent to XML. A JSON Schema (`HREX_schema.json`) is provided for validation.

- File extension: `.hrej`
- Encoding: UTF-8
- Root key: `HamRadioExchange`

An application claiming HREx support **SHOULD** be able to import and export `.hrej` JSON files. JSON support is particularly relevant for web APIs and mobile applications.

**JSON mapping rules:**

| XML concept | JSON equivalent |
|---|---|
| Container element with children | JSON object `{}` |
| Repeated element (e.g. `<QSO>`) | JSON array `[]` |
| Leaf element with text content | JSON string, number, or boolean |
| `xs:dateTime` | ISO 8601 string, e.g. `"2024-01-15T09:30:00Z"` |
| `xs:decimal` / `xs:integer` | JSON number |
| `xs:boolean` | JSON boolean |
| `xs:list` (space-separated values) | JSON array of strings |
| Empty/null element | `null` or omitted key |

**Example minimal JSON:**

```json
{
  "HamRadioExchange": {
    "CreationDate": "2024-01-15T10:00:00Z",
    "LoggingApplication": "MyLogger",
    "LoggingApplicationVersion": "1.0",
    "ProtocolVersion": 0.2,
    "QSOList": [
      {
        "Callsign": "IW1QLH",
        "Band": "20m",
        "Mode": {
          "ModeID": "USB"
        },
        "DateTime": "2024-01-15T09:30:00Z"
      }
    ]
  }
}
```

### 3.3 Format Equivalence

Both formats carry identical semantic content. A conformant converter MUST be able to round-trip between `.hrex` and `.hrej` without data loss. When ambiguity exists between the two formats, the XML representation is authoritative.

---

## 4. Data Types

| Type | Description | XML type | JSON type |
|---|---|---|---|
| `Varchar2(n)` | Variable length string, max n chars | `xs:string` | `string` |
| `Integer` | Integer number | `xs:decimal` | `number` |
| `Decimal(p,s)` | Decimal number, precision p, scale s | `xs:decimal` | `number` |
| `DateTime` | Date and time in UTC, ISO 8601 | `xs:dateTime` | `string` (ISO 8601) |
| `Date` | Date in UTC, ISO 8601 | `xs:date` | `string` (ISO 8601) |
| `Boolean` | True/false | `xs:boolean` | `boolean` |
| `LIST` | Space-separated list of values (XML) / array (JSON) | `xs:list` | `array` |
| Container tag | Structural grouping element | complex type | object |

---

## 5. Structure Conventions

Fields in this document are marked as follows:

| Marker | Meaning |
|---|---|
| **Bold** | Required field (QSO primary key) |
| *Italic* | Required field for the containing object |
| _(unmarked)_ | Optional, null/blank allowed |
| `[suggested]` | Not mandatory but strongly recommended |

---

## 6. Root Structure

The root element `HamRadioExchange` contains file-level metadata and the QSO list.

| Position | Field | Description | Type |
|---|---|---|---|
| 1 | `HamRadioExchange` | Root container | Container |
| 1.1 | `CreationDate` | Date/time of file creation (UTC) | DateTime |
| 1.2 | `LoggingApplication` | Application that produced the file | Varchar2(50) |
| 1.3 | `LoggingApplicationVersion` | Application version | Varchar2(50) |
| 1.4 | `ProtocolVersion` | HREx protocol version | Decimal(6,3) |
| 1.5 | `Notes` | User notes on the file or log | Varchar2(1000) |
| 1.6 | `QSOList` | The list of QSO records | Container |

---

## 7. QSO Structure

Each `QSO` element inside `QSOList` represents a single logged contact. A QSO is uniquely identified by the combination of **Callsign + Band + Mode + DateTime**.

| Position | Field | Description | Type | Ref |
|---|---|---|---|---|
| 1.6.1 | **`Callsign`** | Contacted station callsign | Varchar2(50) | * |
| 1.6.2 | `StationCallsign` | Logging station callsign | Varchar2(50) | [suggested] |
| 1.6.3 | **`Band`** | TX band for logging station | LIST | * [{BANDS}](#91-bands) |
| 1.6.4 | `RxBand` | RX band during split operations | Varchar2(10) | |
| 1.6.5 | **`Mode`** | QSO mode | Complex | * [MODE](#81-mode) |
| 1.6.6 | **`DateTime`** | QSO start date/time (UTC) | DateTime | * |
| 1.6.7 | `EndDateTime` | QSO end date/time (UTC) | DateTime | |
| 1.6.8 | `RstSent` | RST report sent | Varchar2(10) | |
| 1.6.9 | `RstReceived` | RST report received | Varchar2(10) | |
| 1.6.10 | `Frequency` | TX frequency in kHz | Decimal(18,3) | |
| 1.6.11 | `RxFrequency` | RX frequency in kHz (split only) | Decimal(18,3) | |
| 1.6.12 | `Notes` | Notes on the QSO | Varchar2(1000) | |
| 1.6.13 | `Comments` | Comments on the counterpart station | Varchar2(1000) | |
| 1.6.14 | `QslMessage` | Text to print on QSL confirmation | Varchar2(100) | |
| 1.6.15 | `Contest` | Contest data (if applicable) | Complex | [CONTEST](#82-contest) |
| 1.6.16 | `MyStationInfo` | Logging station information | Complex | [STATION INFO](#83-station-info) |
| 1.6.17 | `CounterpartInfo` | Contacted station information | Complex | [STATION INFO](#83-station-info) |
| 1.6.18 | `WorkingConditions` | QSO working conditions | Complex | [WORKING CONDITIONS](#87-working-conditions) |
| 1.6.19 | `Confirmations` | QSO confirmation status | Complex | [CONFIRMATIONS](#88-confirmations) |
| 1.6.20 | `CounterpartReferences` | Award references for the counterpart | Complex | [REFERENCES](#89-references) |
| 1.6.21 | `MyReferences` | Award references for logging station | Complex | [REFERENCES](#89-references) |
| 1.6.22 | `SecondaryCallsign` | Secondary station callsign (SWL only) | Varchar2(50) | |
| 1.6.23 | `SecondaryCounterpartInfo` | Secondary station info (SWL only) | Complex | [STATION INFO](#83-station-info) |

> **\*** = primary key field, required in all conformant implementations.

---

## 8. Sub-structures

### 8.1 MODE

| Position | Field | Description | Type | Ref |
|---|---|---|---|---|
| 1.1 | *`ModeID`* | Mode as defined in HREx | Varchar2(50) | |
| 1.2 | `ADIFMode` | Equivalent ADIF mode | Varchar2(10) | |
| 1.3 | `ADIFSubMode` | Equivalent ADIF submode | Varchar2(10) | |
| 1.4 | `EmissionType` | Emission type category | LIST | [{EMISSION TYPE}](#96-emission-types) |

`ModeID` uses HREx-native mode identifiers (e.g. `USB`, `LSB`, `FT8`, `FT4`, `CW`, `FM`). The `ADIFMode` and `ADIFSubMode` fields provide the corresponding ADIF values for export/import compatibility.

### 8.2 CONTEST

Present only when the QSO was made in the context of a contest.

| Position | Field | Description | Type | Ref |
|---|---|---|---|---|
| 1.1 | *`ContestId`* | Contest identifier code | Varchar2(50) | |
| 1.2 | *`Sent`* | Sent exchange data | Varchar2(20) | |
| 1.3 | *`Received`* | Received exchange data | Varchar2(20) | |

### 8.3 STATION INFO

Used for `MyStationInfo`, `CounterpartInfo`, and `SecondaryCounterpartInfo`.

| Position | Field | Description | Type | Ref |
|---|---|---|---|---|
| 1.1 | `OperatorCallsign` | Operator callsign (if different from station) | Varchar2(50) | |
| 1.2 | `OwnerOperatorCallsign` | Station owner callsign (if different) | Varchar2(50) | |
| 1.3 | `Name` | Station owner name | Varchar2(100) | |
| 1.4 | `Email` | Station owner email | Varchar2(100) | |
| 1.5 | `WebSite` | Station website URL | Varchar2(100) | |
| 1.6 | `Country` | Country information | Complex | [COUNTRY](#84-country) |
| 1.7 | `LocationData` | Location data | Complex | [LOCATION](#85-location) |
| 1.8 | `ExchangeConfirmations` | Confirmation methods accepted by station | LIST | [{EXCHANGE CONFIRMATIONS}](#93-exchange-confirmation-types) |
| 1.9 | `Groups` | Club/association memberships | Complex | [GROUPS](#86-groups) |

### 8.4 COUNTRY

| Position | Field | Description | Type |
|---|---|---|---|
| 1.1 | `CountryName` | Country name as per DXCC | Varchar2(50) |
| 1.2 | *`DXCC`* | DXCC code. Use `0` for maritime/airborne | Integer |
| 1.3 | `Continent` | Continent code | LIST [{CONTINENT}](#92-continents) |
| 1.4 | `ItuZone` | ITU zone | Integer |
| 1.5 | `CqZone` | CQ zone | Integer |
| 1.6 | `Prefix` | Callsign prefix | Varchar2(10) |

### 8.5 LOCATION

| Position | Field | Description | Type |
|---|---|---|---|
| 1.1 | `County` | County | Varchar2(50) |
| 1.2 | `State` | State/Region | Varchar2(50) |
| 1.3 | `Address` | Postal address | Varchar2(200) |
| 1.4 | `City` | City | Varchar2(50) |
| 1.5 | `PostCode` | Postal code | Varchar2(10) |
| 1.6 | `Latitude` | Decimal degrees, negative = south | Decimal(18,6) |
| 1.7 | `Longitude` | Decimal degrees, negative = west | Decimal(18,6) |
| 1.8 | `Altitude` | Altitude above sea level (metres) | Integer |
| 1.9 | `GridSquare` | Maidenhead locator, 4–12 characters | Varchar2(12) |
| 1.10 | `QTH` | QTH description (backward compatibility) | Varchar2(200) |

### 8.6 GROUPS

`Groups` contains one or more `Group` elements representing club or association memberships.

| Position | Field | Description | Type |
|---|---|---|---|
| 1.1.1 | *`GroupName`* | Group/club name (e.g. `SKCC`, `CWOPS`) | Varchar2(50) |
| 1.1.2 | *`Code`* | Member number or identifier | Varchar2(10) |
| 1.1.3 | `SubCode` | Sub-level code (e.g. award tier `T`, `S`, `K`) | Varchar2(10) |

### 8.7 WORKING CONDITIONS

| Position | Field | Description | Type |
|---|---|---|---|
| 1.1 | `AIndex` | Solar A-index at time of QSO | Decimal |
| 1.2 | `KIndex` | Solar K-index at time of QSO | Decimal |
| 1.3 | `AntAz` | Antenna azimuth (degrees) | Decimal |
| 1.4 | `AntEl` | Antenna elevation (degrees) | Decimal |
| 1.5 | `MaxBursts` | Max meteor scatter burst length (seconds) | Decimal |
| 1.6 | `NrBursts` | Number of meteor scatter bursts heard | Decimal |
| 1.7 | `NrPings` | Number of meteor scatter pings heard | Decimal |
| 1.8 | `SolarFluxIndex` | Solar flux index | Decimal |
| 1.9 | `PropagationMode` | Propagation mode | LIST [{PROPMODE}](#94-propagation-modes) |
| 1.10 | `MSShowers` | Meteor shower name (MS QSOs) | Varchar2(20) |
| 1.11 | `StationAntenna` | Antenna description | Varchar2(100) |
| 1.12 | `StationRig` | Radio/transceiver description | Varchar2(100) |
| 1.13 | `MyPower` | Logging station power (Watts) | Decimal(18,3) |
| 1.14 | `CounterpartPower` | Counterpart power (Watts) | Decimal(18,3) |
| 1.15 | `Distance` | Distance between stations (km) | Decimal(18,3) |
| 1.16 | `AntPath` | Antenna path | LIST [{ANTPATH}](#95-antenna-path) |
| 1.17 | `ForceInit` | EME initiating station flag | Boolean |
| 1.18 | `SatelliteMode` | Satellite transponder mode | Varchar2(20) |
| 1.19 | `SatelliteName` | Satellite name/identifier | Varchar2(20) |

### 8.8 CONFIRMATIONS

`Confirmations` contains one `Confirmation` element per confirmation type (QSL, LoTW, eQSL, etc.).

| Position | Field | Description | Type | Ref |
|---|---|---|---|---|
| 1.1.1 | *`ConfirmationType`* | Confirmation system | LIST | [{EXCHANGE CONFIRMATIONS}](#93-exchange-confirmation-types) |
| 1.1.2 | `Sent` | Sent confirmation data | Container | |
| 1.1.2.1 | `Sent/Date` | Date sent | Date | |
| 1.1.2.2 | *`Sent/Status`* | Status | LIST | [{SENT STATUS}](#97-sent-status) |
| 1.1.2.3 | `Sent/Path` | Physical/logical path used | Varchar2(100) | |
| 1.1.2.4 | `Sent/Note` | Notes on sent confirmation | Varchar2(100) | |
| 1.1.3 | `Received` | Received confirmation data | Container | |
| 1.1.3.1 | `Received/Date` | Date received | Date | |
| 1.1.3.2 | *`Received/Status`* | Status | LIST | [{RCVD STATUS}](#98-received-status) |
| 1.1.3.3 | `Received/Path` | Physical/logical path used | Varchar2(100) | |
| 1.1.3.4 | `Received/Note` | Notes on received confirmation | Varchar2(100) | |

### 8.9 REFERENCES

`CounterpartReferences` and `MyReferences` each contain one or more `Reference` elements. Note that `CounterpartReferences` supports `ReferenceConfirmations`; `MyReferences` does not (the logging station's own references do not require third-party confirmation tracking).

| Position | Field | Description | Type | Ref |
|---|---|---|---|---|
| 1.1.1 | *`AwardCode`* | Award program code | Varchar2(20) | [{AWARDCODE}](#99-award-codes) |
| 1.1.2 | *`ReferenceCode`* | Reference identifier (e.g. `I/LI-100`) | Varchar2(20) | |
| 1.1.3 | `Description` | Human-readable description | Varchar2(50) | |
| 1.1.4 | `Group` | Reference group name | Varchar2(20) | |
| 1.1.5 | `SubGroup` | Reference sub-group name | Varchar2(20) | |
| 1.1.6 | `GridSquare` | Reference Maidenhead locator | Varchar2(12) | |
| 1.1.7 | `Alias` | Alternate code (e.g. after renaming) | Varchar2(20) | |
| 1.1.8 | `Score` | Points earned for this reference | Decimal | |
| 1.1.9 | `BonusScore` | Bonus points | Decimal | |
| 1.1.10 | `ReferenceConfirmations` | Per-confirmation-type status | Complex | [REF CONFIRMATION](#810-ref-confirmation) |

### 8.10 REF CONFIRMATION

`ReferenceConfirmations` contains one `ReferenceConfirmation` element per confirmation system.

| Position | Field | Description | Type | Ref |
|---|---|---|---|---|
| 1.1.1 | *`ConfirmedBy`* | Confirmation system | LIST | [{EXCHANGE CONFIRMATIONS}](#93-exchange-confirmation-types) |
| 1.1.2 | `EligibleEndorsements` | Endorsements earned but not yet submitted | LIST of Varchar2(20) | |
| 1.1.3 | `SubmittedEndorsements` | Endorsements submitted for award | LIST of Varchar2(20) | |
| 1.1.4 | `GrantedEndorsements` | Endorsements officially granted | LIST of Varchar2(20) | |

---

## 9. Enumerated Values

### 9.1 Bands

`136kHz`, `600m`, `160m`, `80m`, `60m`, `40m`, `30m`, `20m`, `17m`, `15m`, `12m`, `10m`, `6m`, `4m`, `2m`, `1.25m`, `70cm`, `35cm`, `33cm`, `23cm`, `13cm`, `9cm`, `6cm`, `3cm`, `1.25cm`, `6mm`, `4mm`, `2.5mm`, `2mm`, `1mm`, `submm`

### 9.2 Continents

| Value | Description |
|---|---|
| `NA` | North America |
| `SA` | South America |
| `EU` | Europe |
| `AF` | Africa |
| `OC` | Oceania |
| `AS` | Asia |
| `AN` | Antarctica |

### 9.3 Exchange Confirmation Types

| Value | Description |
|---|---|
| `QSL` | Paper QSL card |
| `LOTW` | ARRL Logbook of the World |
| `EQSL` | eQSL |
| `HRDLOG` | HRDLog |
| `QRZCOM` | QRZ.com logbook |
| `HAMQTH` | HamQTH |
| `HAM365` | Ham365 |
| `CLUBLOG` | Club Log |
| `AWARD_SPECIFIC` | Award-specific confirmation (used in `ReferenceConfirmations` only) |

### 9.4 Propagation Modes

| Value | Description |
|---|---|
| `AS` | Aircraft Scatter |
| `AUE` | Aurora-E |
| `AUR` | Aurora |
| `BS` | Backscatter |
| `ECH` | EchoLink |
| `EME` | Earth-Moon-Earth |
| `ES` | Sporadic E |
| `F2` | F2 reflection |
| `FAI` | Field-Aligned Irregularities |
| `GWAVE` | Ground Wave |
| `INTERNET` | Internet-assisted QSO |
| `ION` | Ionospheric Scatter |
| `IRL` | IRLP |
| `LOS` | Line of Sight |
| `MS` | Meteor Scatter |
| `RPT` | Repeater/Transponder |
| `RS` | Rain Scatter |
| `SAT` | Satellite |
| `TEP` | Trans-Equatorial Propagation |
| `TR` | Tropospheric Ducting |

### 9.5 Antenna Path

| Value | Description |
|---|---|
| `G` | Grey line |
| `O` | Other (default) |
| `S` | Short path |
| `L` | Long path |

### 9.6 Emission Types

| Value | Description |
|---|---|
| `CW` | Morse code (A1A) |
| `PHONE` | Voice (AM, SSB, FM) |
| `DIGITAL` | Digital modes (FT8, FT4, PSK, RTTY, etc.) |

### 9.7 Sent Status

| Value | Description |
|---|---|
| `Y` | Yes — sent |
| `N` | No — not sent |
| `R` | Requested — confirmation requested by counterpart |
| `Q` | Queued — queued for expedition batch |
| `I` | Ignore — not applicable for this confirmation type |

### 9.8 Received Status

| Value | Description |
|---|---|
| `Y` | Yes — received |
| `N` | No — not received |
| `R` | Requested — confirmation requested |
| `I` | Ignore — not applicable for this confirmation type |

### 9.9 Award Codes

The following award codes are defined in this version. This list is extensible via the RFC process.

| Code | Award Name |
|---|---|
| `DXCC` | ARRL DX Century Club |
| `SOTA` | Summits On The Air |
| `POTA` | Parks On The Air |
| `WWFF` | World Flora and Fauna |
| `IOTA` | Islands On The Air |
| `WAS` | ARRL Worked All States |
| `WAC` | IARU Worked All Continents |
| `WAZ` | CQ Worked All Zones |
| `WPX` | CQ World Prefix Award |
| `VUCC` | ARRL VHF/UHF Century Club |
| `WAIP` | ARI Worked All Italian Provinces |
| `IIA` | Italian Island Award |
| `DCI` | Diploma dei Castelli Italiani |
| `WAIL` | Worked All Italian Lighthouses |
| `ARLHS_WLOL` | ARLHS World List of Lights |
| `WCA` | World Castles Award |
| `GIOTA` | Greek Islands On The Air |
| `GIA` | German Islands Award |
| `DIA` | Danish Island Award |
| `IOCA` | Islands of Croatia Award |
| `COTA-9A` | Castles On The Air — Croatia |
| `RDA` | Russian Districts Award |
| `JCC` | Japan Century-Cities Award |
| `WAJA` | Worked All Japanese Prefectures |
| `HOLYLAND` | Holyland Award |
| `ATDA` | All Turkish Districts Award |
| `DME` | Diploma Municipios de España |
| `TPEA` | Trabajadas las Provincias EA |
| `DDFM` | Diplôme des Départements Français |
| `DIFM` | Diplôme des Iles Françaises de Métropole |
| `DIFO` | Diplôme des Iles Françaises d'Outremer |
| `RAC` | RAC Canadian Provinces |
| `USA-CA` | CQ USA-CA Award |
| `WAS` | Worked All States |
| `WUST` | Worked US Territories Award |
| `VK_SHIRES` | VK Shires Award |
| `WAB` | Worked All Britain |
| `WANCA` | Worked All Norwegian Communes |
| `WOEC` | Worked Austrian Capitals |
| `WDRC` | Worked Danube River Countries |
| `H26` | Helvetica 26 Award |
| `POLSKA` | Polska Award |
| `ZWP` | Zamki w Polsce |
| `BCA` | Belgium Castles Award |
| `WAP_WADA` | WAP Worked All Directory Award |
| `CNPA` | Croatian National Parks Award |
| `WHSA` | World Heritage Sites Award |
| `ASC` | ARI Section Code Award |
| `DLI` | Diploma Laghi Italiani |
| `DVV` | Diploma Ville Venete |
| `DTC` | Diploma Porti e Torri Costiere |
| `DIP` | Diploma das Ilhas Portuguesas |
| `CDM` | Certificato del Mediterraneo |
| `DAI` | Diploma Abbazie Italiane |
| `DLD` | DARC DOK Award |
| `ARM` | Award Regia Marina |
| `DRB` | Diploma Reale Borbonico |
| `DMSM` | Diploma Monumenti San Michele |
| `DTMBA` | Diploma Teatri Musei Belle Arti |
| `CATCH22` | CATCH 22 Award |
| `W21M` | Worked 21 Meridian Award |
| `WCQZ15` | Worked CQ Zone 15 |
| `ELK` | Elk Award — Finland |
| `CCC` | RSGB Commonwealth Century Club |
| `SIOTA` | SIOTA |
| `MD_2020` | Marconi Day 2020 |
| `160MMI` | 160 Years of Italian Military Navy |
| `AA` | Antarctica Award |
| `WALA` | Worked All LA Award |
| `CHINESE_PROVINCES` | Worked All Chinese Provinces |
| `RUSSIA` | Russia Award |

---

## 10. ADIF Compatibility

HREx is designed to coexist with ADIF, not replace it unilaterally. Implementors providing ADIF import/export are encouraged to:

- Map `ADIFMode` / `ADIFSubMode` from the HREx `Mode` structure.
- Map ADIF `BAND` to HREx `Band` using the same ADIF band definitions.
- Map ADIF `QSL_SENT` / `QSL_RCVD` to the HREx `Confirmations` entry with `ConfirmationType = QSL`.
- Map ADIF `LOTW_QSL_SENT` / `LOTW_QSL_RCVD` to `ConfirmationType = LOTW`.
- Map ADIF `SOTA_REF` to a `CounterpartReferences/Reference` with `AwardCode = SOTA`.
- Map ADIF `POTA_REF` to a `CounterpartReferences/Reference` with `AwardCode = POTA`.

---

## 11. Versioning Policy

HREx uses **semantic versioning** (`MAJOR.MINOR.PATCH`):

- `MAJOR` — breaking change: existing valid files may no longer validate, or required fields change.
- `MINOR` — backward-compatible addition: new optional fields or new enumerated values.
- `PATCH` — documentation or schema clarification only; no semantic change.

Applications **MUST** store the `ProtocolVersion` they produced. Applications reading HREx files **SHOULD** accept files with a higher `MINOR` version than they implement, ignoring unknown optional fields (forward compatibility).

---

## 12. Known Issues in This Version

The following issues are known in version 0.2 and are candidates for resolution in 0.3:

- **No JSON Schema provided yet** — the JSON format is defined normatively in section 3.2, but a formal `HREX_schema.json` has not been published as part of this version.
- **Award code list completeness** — the `{AWARDCODE}` list reflects awards known at the time of writing; submissions for additional awards are welcome via the RFC process.
- **`ModeID` values not formally enumerated** — `ModeID` is currently a free-text string. A future version may define a normative list, with an extension mechanism for custom modes.

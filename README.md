# HREx — Ham Radio Exchange Protocol

**HREx (Ham Radio Exchange Protocol)** is a structured, hierarchical open standard for exchanging amateur radio contact (QSO) data between applications.

HREx addresses the limitations of the flat-field ADIF format by introducing a fully hierarchical, schema-validated structure with native support for multi-confirmation tracking, award references with endorsements, club memberships, and SWL logging.

> HREx is a free open format. It is not affiliated with the ADIF group.

---

## At a Glance

| | |
|---|---|
| **Current version** | 0.2 |
| **File formats** | XML (`.hrex`, canonical) · JSON (`.hrej`, equivalent) |
| **Validation** | XSD schema provided · JSON Schema in progress |
| **License** | Specification: CC BY 4.0 · Tools: MIT |
| **Author** | Daniele Pistollato IW3HMH |
| **Status** | Draft — open for RFC |

---

## Why HREx?

The [ADIF](https://www.adif.org) format has served the amateur radio community well for decades, but its flat tag-value structure cannot be extended structurally without adding more flat fields. This creates problems for modern logging applications that need to track:

- Multiple confirmation systems simultaneously (QSL, LoTW, eQSL, ClubLog, QRZ.com…)
- Award references from any program (SOTA, POTA, WWFF, DXCC, IOTA…) with endorsement status
- Club and association memberships (SKCC, CWOPS, FISTS…)
- SWL observations as first-class log entries
- Rich station information for both sides of a contact

HREx solves these by grouping related data into named sub-structures, validated by a formal XSD schema.

---

## Quick Example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<HamRadioExchange>
  <CreationDate>2024-06-01T10:00:00Z</CreationDate>
  <LoggingApplication>Log4OM</LoggingApplication>
  <LoggingApplicationVersion>2.x</LoggingApplicationVersion>
  <ProtocolVersion>0.2</ProtocolVersion>
  <QSOList>
    <QSO>
      <Callsign>DX0ABC</Callsign>
      <StationCallsign>IW3HMH</StationCallsign>
      <Band>20m</Band>
      <Mode>
        <ModeID>FT8</ModeID>
        <ADIFMode>FT8</ADIFMode>
        <EmissionType>DIGITAL</EmissionType>
      </Mode>
      <DateTime>2024-06-01T09:15:00Z</DateTime>
      <RstSent>-10</RstSent>
      <RstReceived>-05</RstReceived>
      <Frequency>14074.000</Frequency>
      <Confirmations>
        <Confirmation>
          <ConfirmationType>LOTW</ConfirmationType>
          <Sent><Status>Y</Status></Sent>
          <Received><Status>Y</Status></Received>
        </Confirmation>
      </Confirmations>
    </QSO>
  </QSOList>
</HamRadioExchange>
```

The equivalent JSON (`.hrej`) representation is fully supported. See the [specification](spec/HREX_Protocol_0_2.md) for details.

---

## Repository Structure

```
hrex-standard/
├── spec/
│   ├── HREX_Protocol_0_2.md      ← Normative specification
│   └── schema/
│       ├── HREX.xsd              ← XML Schema (canonical)
│       └── HREX_schema.json      ← JSON Schema (in progress)
├── examples/
│   ├── HREX_SAMPLE.xml           ← Full-featured example
│   └── HREX_MINIMAL.xml          ← Minimal valid file (required fields only)
├── rfcs/                         ← Accepted and pending RFCs
├── README.md
├── RFC_PROCESS.md                ← How to propose changes
├── CHANGELOG.md
├── CONTRIBUTING.md
└── LICENSE
```

---

## Format Support

| Format | Extension | Schema | Status |
|---|---|---|---|
| XML | `.hrex` | `HREX.xsd` | ✅ Canonical, required |
| JSON | `.hrej` | `HREX_schema.json` | ⚠️ Defined, JSON Schema pending |

An application claiming HREx conformance **MUST** support XML import and export. JSON support is strongly recommended, particularly for web and mobile applications.

---

## Known Implementations

| Application | Author | Supported since |
|---|---|---|
| [Log4OM](https://www.log4om.com) | IW3HMH | v0.2 |

Is your application on this list? See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## How to Contribute

HREx evolves through a lightweight RFC process. You can:

- **Report a bug in the spec** — open a GitHub Issue with label `bug`
- **Request a new award code** — open an Issue with label `award-code-request`
- **Propose a new feature** — open an Issue with label `rfc-proposal`
- **Fix a typo or wording** — open a Pull Request directly

Read [RFC_PROCESS.md](RFC_PROCESS.md) for the full process.

---

## Versioning

HREx uses semantic versioning. The current version is **0.2** (draft).

- `MAJOR` — breaking change
- `MINOR` — backward-compatible addition
- `PATCH` — documentation/schema clarification only

See [CHANGELOG.md](CHANGELOG.md) for the version history.

---

## License

- **Specification** (`spec/`, `examples/`): [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- **Tools and code** (if any): [MIT License](LICENSE)

You are free to implement HREx in any application, commercial or otherwise, provided you attribute the original specification.

---

## Contact

For questions about the protocol, open a GitHub Issue.  
For questions about Log4OM's HREx implementation, see the [Log4OM website](https://www.log4om.com).
"# hrex-protocol" 

# HREx RFC Process

## How the HREx Standard Evolves

This document describes how changes to the HREx protocol specification are proposed, discussed, and accepted. The goal is to keep the process lightweight enough that contributors don't need to be lawyers or standards engineers, while providing enough structure to ensure quality and backward compatibility.

---

## Principles

**Openness.** Anyone may propose a change, regardless of affiliation or experience level.

**Transparency.** All proposals and decisions happen in public on the GitHub repository.

**Stability.** The needs of existing implementations are given significant weight. Breaking changes require strong justification.

**Practicality.** Changes should reflect real-world implementation needs, not theoretical ideals. Preference is given to proposals that come with working examples.

---

## Types of Change

Not every proposal follows the same path. Changes are classified as follows:

**Editorial** — Corrections to wording, typos, formatting, or clarifications that do not alter the semantics of the protocol. These can be merged with minimal review.

**Minor** — Addition of new optional fields, new enumerated values (e.g. a new award code or propagation mode), or new optional sub-structures. These require discussion but do not break existing implementations.

**Major** — Changes to required fields, removal of existing fields, changes to enumerated value semantics, or any change that could cause a previously valid file to become invalid (or vice versa). These require a formal RFC document and extended discussion.

---

## The RFC Process (for Minor and Major changes)

### Step 1 — Open an Issue

Start by opening a GitHub Issue with the label `rfc-proposal`. Describe:

- **What** you want to change or add.
- **Why** — the use case or problem it solves.
- **Impact** — does it break existing files? Does it affect existing implementations?

If you are unsure whether a change is minor or major, open the issue anyway and the community will help classify it.

### Step 2 — Discussion

The issue is open for community discussion. Anyone may comment. The goals of this phase are to:

- Understand whether the problem is real and worth solving.
- Explore alternative approaches.
- Identify any backward-compatibility concerns.
- Reach rough consensus on the direction before writing a full proposal.

There is no minimum or maximum duration for this phase; simple proposals may proceed quickly, while contentious ones should be allowed more time.

### Step 3 — Write the RFC Document

If discussion in the issue reaches positive consensus, the proposer (or a volunteer) creates a Pull Request that adds a new file to the `rfcs/` directory. The file should be named `rfc-NNN-short-title.md`, where `NNN` is the next sequential RFC number.

The RFC document should contain the following sections:

```
# RFC-NNN: Short descriptive title

## Status
Draft | Accepted | Rejected | Superseded by RFC-NNN

## Author(s)
Name / Callsign

## Date
YYYY-MM-DD

## Summary
One or two sentences describing the change.

## Motivation
Why is this change needed? What real-world use case does it address?
What is currently impossible or difficult without this change?

## Proposed Change
A precise description of the change, including:
- New or modified fields with their types and constraints
- New or modified enumerated values
- New or modified XSD/JSON Schema elements
- Example XML and JSON showing the new structure

## Backward Compatibility
How does this change affect:
- Existing valid HREx files — do they remain valid?
- Existing implementations — do they need to change to remain conformant?
- The ProtocolVersion number — does MAJOR or MINOR increment?

## Alternatives Considered
What other approaches were considered and why were they rejected?

## Open Questions
Any unresolved issues or decisions left to the review process.
```

### Step 4 — Review

The RFC Pull Request is reviewed by the community. Review comments go in the PR. The RFC document may be revised in response to feedback; significant revisions should be summarised in the PR description.

The following are grounds for requesting changes:

- The proposal introduces a breaking change without sufficient justification.
- The proposed XML/JSON structure conflicts with existing elements.
- The use case is too narrow to justify a protocol-level change (application-specific data belongs in extension fields, not the core spec).
- The proposal lacks working examples.

### Step 5 — Decision

Decisions are made by the **Steering Committee** (see below). A decision is one of:

- **Accept** — the RFC is merged, the spec is updated, the status changes to `Accepted`.
- **Reject** — the RFC is closed with explanation. The issue and RFC file remain for historical reference with status `Rejected`.
- **Defer** — the change is valid but not yet ready (e.g. blocked on another RFC). Status set to `Deferred`.

### Step 6 — Spec Update

Once an RFC is accepted, the Steering Committee updates the following in the same release PR:

- `spec/HREX_Protocol_x.x.md` — the normative specification.
- `schema/HREX.xsd` — the XML Schema.
- `schema/HREX_schema.json` — the JSON Schema.
- `CHANGELOG.md` — with the version bump and summary of changes.

---

## Editorial Changes

Typo fixes, wording clarifications, and purely editorial improvements do not require an RFC. Open a Pull Request directly. At least one Steering Committee member should approve it before merging.

---

## Adding Award Codes

The `{AWARDCODE}` enumerated list is expected to grow over time. Adding a new award code is classified as a **Minor** change and does not require a full RFC. Instead:

1. Open an Issue with label `award-code-request`.
2. Provide: the award name, the sponsoring organisation, a URL for the award program, and the proposed code string (uppercase, no spaces, max 20 characters).
3. After brief verification that the award exists and is active, a Steering Committee member will add it to the spec and schema.

---

## Steering Committee

The Steering Committee is responsible for reviewing RFCs and making decisions. It is intentionally small to avoid paralysis.

**Current members:**

- Daniele Pistollato IW3HMH — founder and editor

The committee will be expanded as the contributor community grows. If you are an active contributor and interested in joining, open an Issue with the label `governance`.

**Decision process:** For minor changes, a single Steering Committee member may approve. For major changes, all active members must have the opportunity to review, and no active member may have an unresolved formal objection before the RFC is accepted.

---

## Versioning

HREx uses semantic versioning `MAJOR.MINOR.PATCH`.

| Change type | Version increment |
|---|---|
| Breaking change (field removed, required field added, enumeration meaning changed) | `MAJOR` |
| Backward-compatible addition (new optional field, new enumerated value) | `MINOR` |
| Documentation or schema clarification only | `PATCH` |

Each accepted RFC must specify which version component it increments. The Steering Committee makes the final call if there is disagreement.

---

## What Does NOT Belong in HREx Core

The following are intentionally out of scope for the core protocol:

- **Application-specific data** — fields meaningful only to one application. Consider application-specific XML namespaces or a documented extension mechanism instead.
- **Real-time signalling** — HREx is a data exchange format, not a protocol for live communication between applications.
- **Authentication or signing** — digital signatures on HREx files are an application concern, not a protocol concern.

If you believe one of these exclusions should be revisited, open an Issue for discussion.

---

## Reference Implementations

The following applications are known to implement HREx. This list is maintained on a best-effort basis:

| Application | Author | Version supported | Notes |
|---|---|---|---|
| Log4OM | IW3HMH | 0.2 | Reference implementation |

To add your application, open a Pull Request updating this table.

---

## Changelog

| Date | Change |
|---|---|
| 2024 | Initial RFC process document created |

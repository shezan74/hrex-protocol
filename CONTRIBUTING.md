# Contributing to HREx

Thank you for your interest in contributing to the Ham Radio Exchange Protocol.

This document covers the practical steps for the most common types of contribution. For the full RFC process, see [RFC_PROCESS.md](RFC_PROCESS.md).

---

## Ways to Contribute

### Report a bug in the specification

If you find an error, ambiguity, or contradiction in the specification document or the XSD schema, open a GitHub Issue with the label `bug`. Include:

- Which section or field is affected.
- What the current text/schema says.
- What you believe it should say, and why.

### Request a new award code

The `{AWARDCODE}` list is intentionally extensible. To request a new entry:

1. Open an Issue with the label `award-code-request`.
2. Provide:
   - Award name (full name)
   - Sponsoring organisation
   - URL for the award program
   - Proposed code string (uppercase, no spaces, max 20 characters, e.g. `SOTA`, `POTA`)
3. A maintainer will verify the award is active and add it to the spec and schema in the next `MINOR` release.

### Propose a new feature or field

See the full process in [RFC_PROCESS.md](RFC_PROCESS.md). In short:

1. Open an Issue with label `rfc-proposal`.
2. Describe the use case and proposed change.
3. If the community reaches consensus, write an RFC document and open a Pull Request.

### Fix a typo or improve wording

For purely editorial changes (no semantic impact), open a Pull Request directly without an Issue. Keep the PR focused — one fix per PR is ideal.

### Add your application to the implementations list

If your application supports HREx, open a Pull Request that adds a row to the implementations table in `README.md`:

```markdown
| [Your App Name](https://your-app-url) | Your callsign | v0.x |
```

---

## Pull Request Guidelines

- **One concern per PR.** Don't mix a typo fix with a schema change.
- **Reference the Issue.** If your PR closes an issue, include `Closes #NNN` in the PR description.
- **Update CHANGELOG.md** for any change that affects the spec or schema. Add your change under `[Unreleased]`.
- **Validate the schema.** If you modify `HREX.xsd`, verify that the example files in `examples/` still validate against it.
- **English only** in spec documents. The specification is written in English to maximise international readability.

---

## Code of Conduct

This project follows basic standards of respectful technical collaboration:

- Critique ideas, not people.
- Welcome contributions from operators of all license classes, backgrounds, and experience levels.
- Keep discussion focused on technical merit.

---

## Questions?

Open an Issue with the label `question`. There are no stupid questions about protocol design.

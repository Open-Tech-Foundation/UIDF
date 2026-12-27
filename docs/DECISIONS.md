# UIDF — Decisions

- **Accepted:** approved by the maintainer.
- **Proposed:** recommended, **not approved yet**. Nothing may be built on it.

New decisions are appended; replaced ones are marked, not deleted.

---

## Accepted

### D1: A standalone OTF standard
2026-12-28. UIDF is its own OTF project. OTF policy does not allow incubating
external projects.
*Rejected:* merging with or extending `.gui` (dotgui.org), the closest existing format.

### D2: Agents first, with a human in the loop
2026-12-28. UIDF is an interchange format for design apps such as Figma and Penpot.
Agents write and read it; people review and adjust the result.

### D3: Stores, never runs
2026-12-28. UIDF persists a design, its behavior and its motion. Rendering, previewing
and code generation are left to consumers.
*Rejected:* a reference renderer or code generator as part of the project.

### D4: Layers are independently consumable
2026-12-28. The layers are structure, appearance, behavior, motion and system. A consumer
may use only the layers it needs.

### D5: Accessibility is built in
2026-12-28. It is part of the core, not an optional extra or a separate layer.

### D6: XML for the design
2026-12-28. Measured on 44 real screens, readable JSON cost about 1.4 to 1.7 times the
tokens of indented XML. JSX cost the same as XML, but it is JavaScript syntax and would
need restricting to stay data.
*Caveat:* measured with OpenAI's public tokenizers; other models will differ.
*Rejected:* JSON, JSX.

### D7: The name UIDF and the extension `.uidf`
2026-12-28. User Interface Description Format. "Description" covers behavior and motion as
well as looks.
*Caveat:* web and package registry checks found no conflict; official trademark registers
have not been searched.
*Rejected:* ODD; UIZ (its meaning depended on ZIP); UIX (used by Oracle for XML interface
files, and by many UI libraries); "Design Format" (suggests looks only).

### D8: Files, folders and sharing
2026-12-28. One `.uidf` file per screen or component. A project is a normal folder, which
works with Git. It is shared as an ordinary `.zip`.
*Rejected:* a special package extension; one file for a whole app, which is costly for
agents to load and causes merge conflicts.

### D9: Layers as sections of one file
2026-12-28. A screen's structure and appearance share one tree; behavior and motion are separate
sections that refer to it by ID. Removing them leaves a valid design.

### D10: JSON for tokens and the manifest
2026-12-28. Tokens use the Design Tokens Community Group (DTCG) format, which requires JSON. Notes go
in description fields, not comments, because parsers drop comments.
*Considered:* STF, which existing token tools cannot read and which is still pre-release.

### D11: Types come from the schema
2026-12-28. A reader never guesses a value's type. It comes from the UIDF schema or a declared
component property. Undeclared properties and wrong types are errors.

### D12: Reuse standards
2026-12-28. DTCG for tokens, ARIA for accessibility roles, CSS rules for layout, SVG for vector paths.

### D13: Standard formatting
2026-12-28. One canonical attribute order, indentation and line breaks. Tools do not rewrite what did
not change.

### D14: Project layout
2026-12-28. The folder layout, manifest fields and path rules in SPEC §3. Readers accept a ZIP with
one outer folder, because common tools create them.

### D15: A safe subset of XML
2026-12-28. No document type declaration, custom entities or processing instructions. This removes the
usual XML attacks and keeps parsers small.

### D16: Stable, readable IDs on every node
2026-12-28. Needed so that changes made in another tool can be matched to the original.
*Cost:* more tokens than leaving IDs off nodes that nothing refers to.

### D17: Accessibility rules
2026-12-28. Roles from WAI-ARIA; required names and image descriptions; missing information makes a
design incomplete, not unreadable, so imports still work.

### D18: Report and keep what is not supported
2026-12-28. Readers report it, never reinterpret it, and keep it on saving or warn first.

### D19: Reader, writer and validator
2026-12-28. Tools declare their own support. OTF does not certify implementations.
*Dropped from the original draft:* renderer, preview runtime and editor classes (D3).

---

## Proposed

None.

---

## Open questions

- **Q1:** Layout and positions, and whether calculated positions may be stored.
- **Q2:** One design across several screen sizes.
- **Q3:** How much state and logic to allow.
- **Q4:** Text and fonts: measurement, fallback, licensing, languages.

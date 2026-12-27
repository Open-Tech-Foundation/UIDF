# UIDF — Specification

**User Interface Description Format, version 0.1 (draft)**

UIDF is an open format for describing user interfaces, including their structure,
appearance, behavior, motion and accessibility.

This document says **what** the format is. The reasons are in
[DECISIONS.md](DECISIONS.md).

> **Draft.** Nothing here is stable, and this version is not complete enough to
> implement. A section marked **[Q*n*]** depends on an open question in
> [DECISIONS.md](DECISIONS.md#open-questions). Element and property names in examples are
> illustrative until the vocabulary is defined.

MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as defined in BCP 14 (RFC 2119 and
RFC 8174) when they appear in capitals.

---

## 1. Scope

A UIDF file records a user interface design so that different tools, people and AI
agents can write it, read it, change it and pass it on.

The usual path is a loop: an agent writes a design, a person adjusts it in a design app,
and the agent reads the changes back.

**UIDF defines** what a design contains, what every part of it means, and what makes it
valid.

**UIDF does not define** how to draw, preview, run or edit a design, or how to turn it
into code. Those belong to the tools that consume it.

A UIDF file is data. It MUST NOT contain executable code, and opening one MUST NOT run
anything.

## 2. Terms

| Term | Meaning |
|---|---|
| **Project** | A folder holding a design: screens, components, tokens and assets |
| **Screen** | Something a user can be taken to, such as Login or Settings. A dialog or menu shown over another screen is also a screen |
| **Component** | A reusable piece, such as a button or card |
| **Instance** | One use of a component |
| **Node** | One element in the tree of a screen or component |
| **Token** | A named design value, such as a color or a spacing size |
| **Layer** | One aspect of a design: structure, appearance, behavior, motion or system |
| **Consumer** | Any tool that reads UIDF |

## 3. Files

### 3.1 Documents

A document describes one screen or one component. It is an XML file with the extension
`.uidf`.

A consumer MUST recognise a document by its root element and namespace, not by its
extension. The namespace is not assigned yet.

### 3.2 Projects

```text
my-app/
├── manifest.json
├── tokens.json
├── screens/
│   ├── login.uidf
│   └── home.uidf
├── components/
│   └── button.uidf
└── assets/
    └── logo.svg
```

- `manifest.json` is REQUIRED and identifies the folder as a UIDF project.
- Every other entry is optional. A project MAY hold only tokens and components, which
  makes it a design system.
- A single document with the assets it uses is also a valid design, without a manifest.

```json
{
  "format": "uidf",
  "version": "0.1",
  "name": "My App",
  "start": "login"
}
```

| Field | Required | Meaning |
|---|---|---|
| `format` | yes | Always `uidf` |
| `version` | yes | The UIDF version the project follows |
| `name` | yes | The project's name, for people |
| `start` | no | The `id` of the first screen |

### 3.3 Sharing

A project is shared as an ordinary ZIP file of its folder. No special extension, file
order or hidden data is needed.

A consumer that opens ZIP files SHOULD also accept one whose entries all sit inside a
single outer folder, because common tools create them that way.

### 3.4 Paths

Paths to files are relative to the project folder, or to the document when there is no
project. They use `/`, and MUST NOT be absolute or lead outside that folder.

A resource outside the project MUST be written as a full URL. A consumer MUST NOT fetch
one without the user or the host application allowing it.

## 4. Syntax

### 4.1 XML

Documents are XML 1.0 with namespaces, encoded in UTF-8, and limited as follows:

- No document type declaration, and so no custom entities.
- No processing instructions, other than an XML declaration at the start.
- Comments are allowed, but carry no meaning and may be lost. Anything worth keeping
  belongs in a `description`.

A consumer MUST reject a document that breaks these limits.

### 4.2 Types

XML attributes are text. Their type always comes from this specification or from a
component's declared properties. A consumer MUST NOT guess a type from how a value looks.

| Type | Written as | Examples |
|---|---|---|
| `string` | Any text | `Log in`, `007` |
| `number` | Decimal digits, with an optional `-` and `.`; no unit | `16`, `-4`, `0.5` |
| `boolean` | `true` or `false` | `true` |
| `enum` | One of a listed set of names | `center` |
| `token` | `$` and the token's path | `$color.primary` |

An unknown property or a value of the wrong type is an error.

### 4.3 Formatting

UIDF will define one standard layout for documents: indentation, line breaks and the
order of attributes. Writers SHOULD use it, so that a small change to a design is a small
change to its file. A writer SHOULD NOT rewrite files whose content did not change.

## 5. Layers

A design has five layers. A consumer MAY support only the ones it needs.

| Layer | Holds | Where |
|---|---|---|
| **Structure** | The tree of nodes, layout, content, accessibility | `<design>` |
| **Appearance** | Fills, borders, effects, type styles | `<design>` |
| **Behavior** | What happens when the user acts | `<behavior>` |
| **Motion** | How things move and change over time | `<motion>` |
| **System** | Tokens, themes, assets | `tokens.json`, `assets/` |

Accessibility is not a layer. It is part of the structure, so no consumer can read a
design without it.

`<behavior>` and `<motion>` refer to nodes by `id`. Nodes never refer back.
Removing either section, or both, MUST leave a valid document that looks the same at rest.

```xml
<uidf version="0.1" kind="screen" id="login" name="Login">
  <design>
    <column id="form" gap="16">
      <image id="logo" src="assets/logo.svg" alt="Acme" />
      <text id="title" role="heading" level="1">Welcome back</text>
      <row id="login-button" role="button" label="Log in" fill="$color.primary">
        <text id="login-text">Log in</text>
      </row>
    </column>
  </design>

  <behavior>
    <on target="login-button" event="activate" navigate="home" />
  </behavior>

  <motion>
    <animate target="form" on="enter" from="fade" duration="300" />
  </motion>
</uidf>
```

## 6. Identity

IDs let an agent see that a button moved, rather than that one vanished and another
appeared.

- Every document and every node MUST have an `id`.
- A node's `id` is unique within its document. A document's `id` is unique among the
  project's documents of the same kind.
- An `id` starts with a lowercase letter and contains only lowercase letters, digits and
  hyphens. It SHOULD describe the thing: `login-button`, not `node-47`.
- An `id` is not shown to users. The separate `name` is for people and may change freely.
- A tool that edits a design MUST keep the `id` of every node it keeps, including nodes
  that were moved or restyled. A copied node gets a new `id`.
- A reference that points to nothing is an error.

## 7. Structure

### 7.1 Nodes

A document's design is a tree. Children are drawn in order, so a later sibling appears
above an earlier one where they overlap.

The node types are containers, text, shapes, images and component instances. Their full
list and properties are not defined yet.

### 7.2 Layout [Q1] [Q2]

Lengths are in logical units, not physical pixels, so a design does not depend on the
density of a screen.

Not defined yet: how containers place and size their children, how a node is positioned
freely, whether calculated positions may be stored, and how one screen adapts to several
sizes.

### 7.3 Components

A component declares each property it accepts, with a type:

```xml
<uidf version="0.1" kind="component" id="product-card" name="Product card">
  <properties>
    <property name="code" type="string" />
    <property name="count" type="number" default="0" />
  </properties>
  <design>
    <column id="root" gap="8" />
  </design>
</uidf>
```

An instance names the component and sets its properties. It MUST NOT set one that the
component does not declare. A project MUST contain every component it uses.

Variants, slots and changes made inside a single instance are not defined yet.

## 8. Accessibility

Accessibility information sits on the node it describes.

- **Roles** use the names and meanings of WAI-ARIA. A node that a user can act on MUST
  have a role.
- **Names.** A node that a user can act on MUST have an accessible name, from its `label`
  or its text.
- **Images** MUST have an `alt` text or be marked `decorative="true"`.
- **Reading order** is the order of the tree, unless the document states another.
- **States**, such as checked or expanded, come from the design's own state. They are not
  written a second time.

A design imported from another tool may lack this information. A writer MUST NOT make it
up without saying so. The document is then **incomplete**: it can be read, and a
validator reports what is missing.

Low contrast and small touch targets are warnings, because they depend on the theme and
where the design is used.

## 9. Appearance

Appearance covers fills, borders, corners, shadows, effects, opacity, clipping and type
styles. Vector paths use SVG path syntax.

Text and fonts are an open question **[Q4]**: measurement, fallback, licensing, languages,
and how white space in text is treated.

The properties are not defined yet.

## 10. Behavior [Q3]

Behavior says what a design does in response to the user, such as going to another
screen. It is a declaration, never a script. It cannot reach the network, files or the
device.

Every event and action will have an exactly defined result, so two consumers that support
behavior reach the same outcome.

The events and actions, and how much state and logic to allow, are not decided.

## 11. Motion

Motion says how something changes over time: what changes, for how long, and with which
easing. Durations are in milliseconds.

- Motion changes only how things look. It MUST NOT change the design's state.
- A node's own properties are its state at rest.
- A consumer that plays motion SHOULD respect the user's reduced-motion setting.

The properties that can move, easing and transitions between screens are not defined yet.

## 12. System

### 12.1 Tokens

Tokens are stored in `tokens.json`, in the Design Tokens Community Group (DTCG) format,
unchanged. UIDF adds nothing to that file, so any DTCG tool can use it.

A document refers to a token with `$` and its path. For `primary` inside the group
`color`, that is `$color.primary`. A token whose type does not suit the property is an
error.

Themes are not defined yet.

### 12.2 Assets

Images and fonts are ordinary files in `assets/`. A design SHOULD contain every asset it
needs. A consumer that replaces a missing font or image MUST report it.

## 13. What a consumer does not support

A consumer that meets something it does not support:

- MUST NOT treat it as something else;
- MUST report it;
- MUST keep it when saving, or warn the user before it is lost.

This is what lets a design pass through a tool that knows only some of the layers.

## 14. Errors

| Kind | Example |
|---|---|
| **Syntax** | The document is not well-formed XML |
| **Structure** | An unknown element or property, or a value of the wrong type |
| **Reference** | A target, component, screen or token that does not exist |
| **Missing asset** | An image that is not in the project |
| **Incomplete** | A button with no accessible name |
| **Unsupported** | A UIDF version the consumer does not know |

An error message SHOULD name the file, the node's `id`, the problem and a likely fix, so
that an agent can correct its own work:

> `screens/login.uidf`, `login-button`: unknown token `$color.primry`. Did you mean
> `$color.primary`?

## 15. Conformance

| Class | Does |
|---|---|
| **Reader** | Reads documents and projects, and follows sections 13 and 14 |
| **Writer** | Produces only valid documents, and keeps IDs as section 6 requires |
| **Validator** | Reports every error in section 14 |

A tool states for itself which classes and layers it supports. The Open Tech Foundation
does not license, certify, approve or verify implementations.

## 16. Security

Designs come from strangers. A consumer MUST treat every file as untrusted:

- Limit file size, nesting depth, node count and unpacked ZIP size.
- Refuse ZIP entries whose paths lead outside the project.
- Never run scripts found in an asset, including in SVG files.
- Never contact the network merely because a design was opened.

## 17. Versions

The format version is written in the manifest and in every document. Before 1.0, any
version may break earlier files. A consumer MUST report a version it does not support,
and MUST NOT guess.

## 18. Related standards

- [XML 1.0](https://www.w3.org/TR/xml/)
- [WAI-ARIA](https://www.w3.org/TR/wai-aria/)
- [Design Tokens Community Group format](https://www.designtokens.org/)
- [SVG 2](https://www.w3.org/TR/SVG2/)

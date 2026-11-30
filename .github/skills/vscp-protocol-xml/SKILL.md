---
name: vscp-protocol-xml
description: Create, edit, or review the VSCP protocol specification XML in tools/vscp-protocol/vscp-protocol.xml using the repository's XSD.
---

# VSCP protocol XML

Use this skill when changing the VSCP protocol model in `tools/vscp-protocol/vscp-protocol.xml`, reviewing its XML structure, or updating related generated protocol definitions.

## Sources of truth

- Treat `tools/vscp-protocol-schema/vscp-protocol-schema.xsd` as the structural authority.
- Treat `tools/vscp-protocol/vscp-protocol.xml` as the canonical protocol model and follow its existing formatting, language annotations, and modeling notes.
- The XSD validates XML structure and data types; it does not establish that protocol meanings, IDs, field positions, or frame layouts are semantically correct. Preserve surrounding protocol conventions and verify domain details rather than inventing them.

## Schema essentials

- The root is `specification`, in namespace `http://www.blue-andi.de/vscp/xml-schema/vscp-protocol/1.0`. Keep that default namespace and the existing `xsi:schemaLocation` on the protocol document.
- `specification` may contain `vscp-classes`, `type-definitions`, and `levels`, in that order. Its optional `version` must have three numeric components (`major.minor.patch`).
- A `vscp-class` contains required `name` and `token`, then optional `description` and `vscp-types`. A `vscp-type` contains required `name`, then optional `token`, `description`, `frame-selector`, and at most one of `frames` or `frames-ref`.
- A `frame` requires `name`; its `description` and `elements` are optional. An `element` requires `name` and may have `description`, `bitfield`, `enumeration`, and `sub-elements`, in that order.
- Element attributes `pos`, `length`, `id`, bit positions, enum IDs, and range bounds are unsigned integers. `optional` is an XML boolean. The XSD permits many of these attributes to be absent; do not assume that optional-in-the-schema means suitable to omit from the model.
- `name` and `description` support a `lang` attribute. `token` is an XML `NMTOKEN`.
- `bitfield` contains `bit` text values with optional unsigned `pos`; `enumeration` contains `enum` text values with optional unsigned `id`. A `sub-element` requires `name`, may have `description` and `enumeration`, and may specify unsigned `begin` and `end`.
- `type-definitions` contains entries with required string `name` and unsigned `size`. Each `level` requires a `name` and a `vscp-class-id-range` with unsigned `begin` and `end`.
- `frames-ref` is text containing a path to another `frames` node. Preserve the existing path convention and use it to share identical frame definitions instead of duplicating them.

## Modeling and editing workflow

1. Read the relevant class/type/frame definitions and the modeling notes near the top of `vscp-protocol.xml` before editing.
2. Keep children in the XSD sequence order. Do not add XML elements or attributes that the XSD does not define.
3. Use `elements` for byte-level fields and their types; use `sub-elements` for subdivisions within a field. Use `enumeration` for allowed values and `bitfield` for individual bits. The repository notes that bitfields and enumerations are supported only when the element is not an array.
4. For a required first item followed by optional array items, follow the repository convention of setting `optional="false"` on that first element. For multi-frame events, use `frame-selector` with the appropriate `pos` and `type`.
5. Reuse an existing `frames` definition with `frames-ref` only when the layouts are identical. Avoid changing shared frames in ways that unintentionally alter other types.
6. Make the smallest necessary XML change. Preserve IDs and established tokens unless the request explicitly requires changing them; check for conflicts before assigning new values.
7. Validate the edited XML against `tools/vscp-protocol-schema/vscp-protocol-schema.xsd` with an available XML Schema validator. Resolve validation errors; if no validator is available, state that schema validation could not be run instead of claiming the XML is valid.
8. When the protocol model changes, check whether generated definitions need refreshing. The repository provides `tools/scripts/generate_vscp_events.bat` and `tools/scripts/generate_vscp_type_headers.bat`; inspect their expected working directory and resulting changes before running them.

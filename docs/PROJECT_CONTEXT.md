# .NET implementation context

The user requested a new repository and a .NET desktop rebuild similar to the adjacent Network Health Reporter application. Network Health Reporter uses .NET 8 and Avalonia 11.2.5 with a dark Fluent interface. This project uses that stack without copying its application source or assets.

The Gemini share was initially unreadable beyond its title. The user subsequently supplied the complete initial build prompt and explicitly confirmed **.NET design only**. That pasted specification is authoritative and retained in `INITIAL_BUILD_PROMPT.md`.

## Translation

- Flask form/uploads → native Avalonia CSV import and editable text panels.
- Flask POST `/generate` → C# compiler service and native save dialog.
- Jinja2 template → `FortiOsRenderer`, keeping all CLI syntax separate from parsing.
- Python `csv.DictReader` → .NET `TextFieldParser`, including quoted multiline fields.
- Python encoding fallback → strict UTF-8, then Windows-1252.
- localStorage theme → a local application-data theme preference.
- Python dictionaries → insertion-ordered C# dictionaries for deduplication.

The provisional interface/routing generator from the first repository commit was replaced when the actual specification arrived. Current generation is limited to firewall objects and policies, matching that specification. No interface, VLAN, hostname, VDOM-mode, routing or other system configuration is emitted.

## Intentional validation additions

Malformed CSV, duplicate headers/IDs/group names, invalid IP/range/FQDN/service values, control characters, object/group collisions and cyclic groups produce diagnostics and block export. Missing columns or cells never cause dictionary lookup exceptions. Existing firewall object names remain supported without target verification. Nested generated groups are ordered before their parents.

UTM and SNAT omissions follow the prompt exactly. The sample's protocol-cleaning typo is interpreted as whitespace removal, without changing TCP to UDP. Zone and quoted text values are escaped; nonempty profile names are passed through as target references.

## Compatibility update (v0.2.1)

The user clarified the naming convention: `/32` hosts use `_H` rather than `_N32`; network, range and TCP/UDP patterns remain as before. Supplied `IPG_`, `SG_` and `PG_` names are retained. The user explicitly authorized generating both TCP and UDP services when transport is unspecified, and allocating unused numeric IDs above the source maximum for `_REV` identifiers. Both transformations are reported and configurable in the UI/CLI.

Wildcard FQDN suffixes are validated while preserving their original name/value. `Allow` translates to `accept`. Named service references preserve spaces. Vendor-labelled expressions and protocol-prefixed/suffixed port lists are parsed, with reported assumptions for unspecified transport and reported punctuation corrections. Customer input data and its generated configuration stay local in ignored artifacts; regression fixtures use synthetic addresses and names.

## Verification boundary

Tests cover the supplied acceptance data and .NET desktop behavior through Avalonia's headless renderer. Screenshots are rendered from the actual application. No physical or virtual FortiGate has been used for CLI acceptance or deployment. No live device, database or web service is required.

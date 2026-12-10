# Changelog

All notable changes to **RuleForge · Firewall Policy Studio** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.3.0] - 2026-12-06

### Added
- **Multi-Vendor PAN-OS & Panorama Compiler:** Added Palo Alto Networks PAN-OS `set` command compilation with Panorama device group (`set device-group`, `set shared`) and standalone rulebase output, static address groups, custom services, security policies, and SNAT translation rules.
- **Custom Services, Service Groups & VIP / DNAT Support:** Added dedicated **Services** and **Virtual IPs** CSV ingestion, standalone compilation, and policy cross-referencing for FortiOS (`config firewall vip`, `config firewall service group`) and PAN-OS destination NAT.
- **IPv6 & Superset Shadowing Audit:** Added IPv6 host/subnet parsing (`config firewall address6` on FortiOS) and pre-flight superset shadowing diagnostics when a broader earlier rule covers a subsequent rule.
- **Reverse CLI Import:** Added **Import CLI…** in the desktop toolbar and `import-cli` in the CLI tool to convert existing FortiOS `.conf` or PAN-OS `.set` scripts back into editable RuleForge CSV tables.
- **Template Export Center & Audit CSV:** Added one-click export for example and header-only CSV templates across all schemas, plus **Export Audit CSV…** (`ruleforge_diagnostics_audit.csv`) for change-board peer review.
- **Startup Auto-Update Check & Title-Bar Pill:** Added non-blocking startup release checks against the official LazyAutomatar/Firewall-Configuration-Tool releases with a clickable title-bar `Update` pill, release-notes preview, mandatory SHA-256 verification, PE header validation, and silent installer upgrade flow.
- **3-Way Theme Sync & Auto-DPI Scaling:** Added synchronized Dark, Light, and System Default theme switching across the title bar, Settings, and OS theme, paired with automatic high-DPI scaling, title-bar zoom controls, and <kbd>Ctrl</kbd>+<kbd>+</kbd>/<kbd>-</kbd>/<kbd>0</kbd> shortcuts.
- **Credential Masking on CLI Import:** Passwords, pre-shared keys, API tokens and private keys found in imported object or policy comments are replaced with `[REDACTED]` before they reach the CSV tables, UI or exports.
- **Buy Me a Coffee & Licensing:** Added **Buy Me a Coffee** creator support button in **About**, `EULA.txt`, and `LICENSE.md`.

### Changed
- **Modular Input Compilation:** Eliminated mandatory policy CSV constraints—compile standalone address objects, address groups, custom services, VIPs, or full combined workspaces independently.
- **Fluent Desktop Design:** Compact title bar that leaves room for the window buttons, theme-aware dialogs and tables, and **Edit source →** navigation back to flagged CSV rows.
- **Settings:** Zone aliases are now edited in one place, above the editor on **Inputs**; Settings explains where to find them.

---

## [0.2.0] - 2026-10-25

### Added
- **Reverse ID Assignment:** Configurable handling for descending or `_REV`-suffixed policy IDs with unused numeric ID allocation above the highest supplied ID.
- **Unspecified Bare Port Resolution:** Configurable strategy (`Both TCP and UDP`, `TCP Only`, `UDP Only`, or `Reject`) when protocols are omitted on numeric ports.
- **UTM Security Profile Attachment:** Automatic detection of `Web_Filter`, `IPS_Sensor`, `App_Control`, and `SSL_Inspection` columns in policy CSVs.
- **Dynamic Zone Mapping:** Runtime configuration of `LAN Zone` and `WAN Zone` aliases.

---

## [0.1.0] - 2026-10-23

### Added
- **Initial Production Release:** Deterministic offline FortiOS policy compiler enforcing dependency order (`address` -> `addrgrp` -> `service custom` -> `policy`), delimiter/whitespace normalization, UTF-8/CP1252 decoding, and standalone CLI runner.

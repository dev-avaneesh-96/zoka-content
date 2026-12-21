# Changelog

All notable content releases for `zoka-content` are documented in this file.

## [1.0.0] — 2026-12-21

### Added
- Initial public content repository created for the Zoka interview preparation platform.
- Root `manifest.json` (schema v1, content v1.0.0) with file paths, counts, and SHA-256 checksums.
- JSON schemas: `schemas/content-schema.json` and `schemas/manifest-schema.json`.
- Migrated all initial structured JSON content from the Zoka application without modifying IDs or removing optional fields:
  - **Categories**: 12
  - **Technologies**: 3 (`javascript`, `react`, `react-native`)
  - **Topics**: 28 (`javascript`: 9, `react`: 9, `react-native`: 10)
  - **Guides**: 9 (`javascript`: 3, `react`: 3, `react-native`: 3)
  - **Questions**: 36 (`javascript`: 12, `react`: 12, `react-native`: 12 — 3 per difficulty level per technology)
- Total JSON content files migrated: 13 (plus `manifest.json` and 2 schema files = 16 JSON files total).

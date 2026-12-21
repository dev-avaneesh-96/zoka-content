# Changelog

## [1.3.0] - 2026-12-22

### Phase 7.1 – Final Interview Question Coverage & Accuracy Audit

- **React (96 -> 97 questions)**:
  - Updated `react-q-091` to explicitly identify `useFormStatus` as a `react-dom` (web-only) API unavailable in React Native.
  - Updated `react-q-092` to clarify React 19 `use()` requires a stable/cached Promise created outside render and integrates with Error Boundaries (cannot be wrapped in `try/catch`).
  - Added `react-q-097` (Senior, Comparison) covering React Server Components (RSC) vs Client Components and framework/bundler requirements.
- **React Native (96 -> 96 questions)**:
  - Updated `rn-q-051` with version-specific Hermes V1 status (experimental opt-in in RN 0.82; default in RN 0.84).
  - Updated `rn-q-096` to document the exact milestone progression (0.68 -> 0.76 -> 0.82 New Architecture only -> 0.84 Hermes V1 by default).
- **JavaScript (106 -> 106 questions)**:
  - Audited and confirmed browser vs Node.js distinctions (`js-q-087`, `js-q-097`) are accurate; no edits required.
- Updated `manifest.json` SHA-256 checksums, counts (299 total questions), and `contentVersion` to `1.3.0`.

All notable content releases for `zoka-content` are documented in this file.

## [1.2.0] — 2026-12-22

### Added
- 18 interview-verified questions filling real coverage gaps (+6 JS security/testing/AbortController/hoisting/async, +6 React 19 hooks/testing/migration/core-vs-DOM, +6 RN vs-native/push-notifications/rollbacks/CI-CD/Expo-CNG/New-Arch-timeline).

### Changed
- Improved 22 existing questions across JS, React, and React Native: browser/Node runtime scoping, prototype-pollution guard in deepMerge, current RN New Architecture defaults (0.76+/0.82+), React 19 ref/Compiler clarity, and MCQ explanation feedback.
- Total catalog: **3 technologies, 12 categories, 95 topics, 30 guides, 298 questions**.

## [1.1.0] — 2026-12-22

### Added
- Major learning content expansion across all three existing technologies (zero existing IDs changed or removed):
  - **JavaScript**: 35 topics (+26), 10 guides (+7), 100 questions (+88)
  - **React**: 30 topics (+21), 10 guides (+7), 90 questions (+78)
  - **React Native**: 30 topics (+20), 10 guides (+7), 90 questions (+78)
- Total catalog size: **3 technologies, 12 categories, 95 topics, 30 guides, 280 interview questions**.
- Recalculated SHA-256 checksums for every modified JSON file in `manifest.json`.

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

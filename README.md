# zoka-content

Central, publicly readable learning content repository for the **Zoka** developer interview preparation platform.

This repository contains **only** structured UTF-8 JSON content, JSON schemas, and documentation—no application JavaScript/JSX source code, tokens, or secrets.

## Repository Structure

```text
zoka-content/
├── README.md
├── manifest.json
├── CHANGELOG.md
├── content/
│   ├── categories.json
│   └── technologies/
│       ├── javascript/
│       │   ├── technology.json
│       │   ├── topics.json
│       │   ├── guides.json
│       │   └── questions.json
│       ├── react/
│       │   ├── technology.json
│       │   ├── topics.json
│       │   ├── guides.json
│       │   └── questions.json
│       └── react-native/
│           ├── technology.json
│           ├── topics.json
│           ├── guides.json
│           └── questions.json
└── schemas/
    ├── content-schema.json
    └── manifest-schema.json
```

## Public Fetch URLs (Unauthenticated Raw GitHub)

- **Manifest**:
  `https://raw.githubusercontent.com/dev-avaneesh-96/zoka-content/main/manifest.json`
- **Categories**:
  `https://raw.githubusercontent.com/dev-avaneesh-96/zoka-content/main/content/categories.json`
- **Technology files pattern**:
  - `https://raw.githubusercontent.com/dev-avaneesh-96/zoka-content/main/content/technologies/<tech-id>/technology.json`
  - `https://raw.githubusercontent.com/dev-avaneesh-96/zoka-content/main/content/technologies/<tech-id>/topics.json`
  - `https://raw.githubusercontent.com/dev-avaneesh-96/zoka-content/main/content/technologies/<tech-id>/guides.json`
  - `https://raw.githubusercontent.com/dev-avaneesh-96/zoka-content/main/content/technologies/<tech-id>/questions.json`
- **Schemas**:
  - `https://raw.githubusercontent.com/dev-avaneesh-96/zoka-content/main/schemas/content-schema.json`
  - `https://raw.githubusercontent.com/dev-avaneesh-96/zoka-content/main/schemas/manifest-schema.json`

## How Zoka Consumes This Repository

1. Fetch `manifest.json` to inspect `contentVersion`, `stats`, file paths, and SHA-256 checksums.
2. Fetch `content/categories.json`.
3. For each entry in `manifest.technologies`, fetch the four JSON files referenced under `files`.
4. Note: `guides.json` maps directly to `learningContents` in the Zoka content catalog.

## Adding a New Technology (No App Engine Changes Required)

1. Create `content/technologies/<tech-id>/` (lowercase kebab-case, e.g. `python`, `flutter`, `swift`).
2. Add the four JSON files conforming to `schemas/content-schema.json`:
   - `technology.json`
   - `topics.json`
   - `guides.json`
   - `questions.json`
3. Add a new entry to `technologies` in `manifest.json` with accurate `counts`, `files`, and SHA-256 `checksums`.
4. Increment `contentVersion` and update `lastUpdated` (ISO 8601 UTC) and `stats` in `manifest.json`.
5. Validate JSON syntax, unique IDs, foreign keys, and MCQ invariants before committing.

### Example `manifest.json` Technology Entry

```json
{
  "id": "python",
  "name": "Python",
  "shortName": "Py",
  "order": 4,
  "counts": { "topics": 1, "guides": 1, "questions": 4 },
  "files": {
    "metadata": "content/technologies/python/technology.json",
    "topics": "content/technologies/python/topics.json",
    "guides": "content/technologies/python/guides.json",
    "questions": "content/technologies/python/questions.json"
  }
}
```

## Adding a Topic, Guide, or Question

- **Topic**: Append to `content/technologies/<tech-id>/topics.json`. Use a unique ID (e.g., `py-generators`). Reference an existing `technologyId` and `categoryId`.
- **Guide**: Append to `content/technologies/<tech-id>/guides.json`. Prefix IDs with `lc-` (e.g., `lc-py-generators`). Ensure `topicId` exists and matches `technologyId`.
- **Question**: Append to `content/technologies/<tech-id>/questions.json`. Follow `<prefix>-q-NNN` (e.g., `js-q-013`, `react-q-013`, `rn-q-013`).
- For `multiple-choice` questions, include at least 2 `options` with **exactly 1** option having `"isCorrect": true`.

## ID & Versioning Conventions

- Use lowercase `kebab-case` for all IDs and folder names.
- Never reuse or rename published IDs (clients may cache bookmarks/progress by ID).
- **Content Versioning (SemVer)**:
  - **Patch** (`1.0.x`): Typo fixes, wording improvements, code output corrections.
  - **Minor** (`1.x.0`): New topics, guides, questions, categories, or technologies.
  - **Major** (`x.0.0`): Breaking schema changes or renamed/removed entities.

## Validation Checklist

Before committing changes:
1. All files are valid UTF-8 JSON.
2. Every entity `id` is unique within its collection.
3. All `technologyId`, `categoryId`, `topicId`, and `relatedTopicIds` resolve to valid entries.
4. `difficulty` is one of: `beginner`, `intermediate`, `senior`, `expert`.
5. `type` is one of: `conceptual`, `output-based`, `coding`, `debugging`, `scenario-based`, `architecture`, `multiple-choice`, `practical-implementation`, `comparison`.
6. Every MCQ has at least 2 options and exactly 1 `isCorrect: true`.
7. Every path and SHA-256 checksum in `manifest.json` matches the actual file.

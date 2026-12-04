# Structured Data

This directory holds normalized catalogue records. Markdown documentation defines schemas and quality rules; data files hold entity rows and claim-level evidence.

## File conventions

- UTF-8 CSV.
- One row per entity, relationship, event, source, or claim.
- Stable IDs; never recycle IDs.
- Keep source facts and project interpretations separate.
- Do not mark a dataset COMPLETE while records lack evidence locators.
- Blank means not yet researched; UNKNOWN means the source material has been checked and does not specify the value.
- Relationship rows are independently evidenced assertions, not automatic consequences of entity records.
- Preserve Japanese source terminology when an official English localization has not been checked.

## Current record counts

| File | Rows | State |
|---|---:|---|
| characters.csv | 21 | Partial character foundation |
| quirks.csv | 19 | Partial Quirk catalogue |
| episodes.csv | 2 | First episode and post-finale special only |
| arcs.csv | 0 | Schema only |
| locations.csv | 0 | Schema only |
| organizations.csv | 1 | U.A. High School |
| events.csv | 0 | Schema only |
| sources.csv | 26 | Official anime-site source register |
| claims.csv | 44 | Evidence-backed claims |
| character_quirk_links.csv | 20 | Character–Quirk relationships |
| character_organization_links.csv | 20 | Class 1-A enrollment links |
| episode_arc_links.csv | 0 | Schema only |
| character_appearances.csv | 0 | Schema only |

## Population sequence

1. Validate source register and character seeds.
2. Establish the full episode register and official metadata.
3. Populate Quirks and character–Quirk links from verified character and episode evidence.
4. Add arcs and episode–arc links with explicit source attribution for boundaries.
5. Populate locations, organizations, events, and their relationships.
6. Audit all foreign keys, source IDs, continuity classes, and verification states.

See `docs/DATA_DICTIONARY.md`, `docs/INGESTION_PROTOCOL.md`, and `docs/RELATIONSHIP_MODEL.md`.

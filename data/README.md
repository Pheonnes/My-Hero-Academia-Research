# Structured Data

This directory holds normalized catalogue records. Markdown documentation defines schemas and quality rules; data files hold entity rows and claim-level evidence.

## Current status

The catalogue tables are being initialized. A name appearing in a queue is not a verified biography or canon claim. Rows must carry a verification status and source/locator fields before being treated as researched facts.

## File conventions

- UTF-8 text.
- CSV for flat tables; JSONL for nested records when required.
- One row per entity, relationship, event, source, or claim.
- Stable IDs; never recycle IDs.
- Keep source facts and project interpretations separate.
- Do not mark a dataset COMPLETE while records lack evidence locators.
- Blank means not yet researched; UNKNOWN means the source material has been checked and does not specify the value.
- Relationship rows are independently evidenced assertions, not automatic consequences of entity records.

## Current tables

- `characters.csv`
- `quirks.csv`
- `episodes.csv`
- `arcs.csv`
- `locations.csv`
- `organizations.csv`
- `events.csv`
- `sources.csv`
- `claims.csv`
- `character_quirk_links.csv`
- `character_organization_links.csv`
- `episode_arc_links.csv`
- `character_appearances.csv`

## Population sequence

1. Validate source register and character seeds.
2. Establish episode IDs and official metadata.
3. Populate Quirks and character–Quirk links from verified character and episode evidence.
4. Add arcs and episode–arc links with explicit source attribution for boundaries.
5. Populate locations, organizations, events, and their relationships.
6. Audit all foreign keys, source IDs, continuity classes, and verification states.

See `docs/DATA_DICTIONARY.md`, `docs/INGESTION_PROTOCOL.md`, and `docs/RELATIONSHIP_MODEL.md`.

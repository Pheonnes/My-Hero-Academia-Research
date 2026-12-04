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

## Planned tables

- characters.csv
- quirks.csv
- episodes.csv
- arcs.csv
- locations.csv
- organizations.csv
- events.csv
- sources.csv
- claims.csv
- character_quirk.csv
- character_relationships.csv
- character_organizations.csv
- arc_episodes.csv

See docs/DATA_DICTIONARY.md and docs/INGESTION_PROTOCOL.md.

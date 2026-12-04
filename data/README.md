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
| episodes.csv | 47 | Episodes 1–41, 96, 112, 113, 121, 138, and post-finale special |
| episode_archive_audit.csv | 13 | Official archive page coverage observations |
| arcs.csv | 0 | Schema only |
| locations.csv | 0 | Schema only |
| organizations.csv | 1 | U.A. High School |
| events.csv | 0 | Schema only |
| sources.csv | 86 | Official anime-site and independent metadata sources |
| claims.csv | 176 | Claim-level evidence rows |
| record_revision_archive.jsonl | 1 | Reconciliation audit pointer; superseded variants are preserved in CHANGE_HISTORY.md and Git history |
| character_quirk_links.csv | 20 | Character–Quirk relationships |
| character_organization_links.csv | 20 | Class 1-A enrollment links |
| episode_arc_links.csv | 0 | Schema only |
| character_appearances.csv | 0 | Schema only |

## Revision and change history

The record_revision_archive.jsonl file points to reconciliation audit records. Superseded synopsis variants are documented in docs/CHANGE_HISTORY.md; original row revisions remain available through Git history. Canonical CSV tables contain one row per stable ID.

## Episode archive audit

The audit establishes official listing coverage for the numbered TV sequence No.1–170, using season archives and legacy archive pages. It records overlaps instead of double-counting them. Individual episode detail pages have not all been ingested. `No.170+1 More` and `I am a hero too` are separately listed and remain distinct from the 170 numbered episodes.

The episode dataset currently has forty-seven records: regular episodes No.1–41, No.96, No.112, No.113, No.121, and No.138; plus the separately classified post-finale No.170+1 More special. MHA-EP-001 through MHA-EP-004 integrated No.2–13; MHA-EP-005 integrated Season 2 No.14–17; MHA-EP-006 integrated No.18–19; MHA-EP-007 integrated No.20–23; MHA-EP-008 covered No.24–27; MHA-EP-009 covered No.28–29; MHA-EP-010 covered No.30–31; MHA-EP-011 covered No.32–33; MHA-EP-012 covered No.34–35; MHA-EP-013 covered No.36–37; MHA-EP-014 covered No.38–39; MHA-EP-015 covered No.40–41. Episode No.10's official-page date anomaly is documented in docs/CHANGE_HISTORY.md. Japanese original titles and Japan broadcast dates are retained; synopsis summaries are project translations/paraphrases, not official English copy.

## Population sequence

1. Continue individual episode records in chronological batches from official detail pages.
2. Audit all special, OVA, anime-original, recap, and film-related episode material separately.
3. Populate Quirks and character–Quirk links from verified character and episode evidence.
4. Add arcs and episode–arc links with explicit source attribution for boundaries.
5. Populate locations, organizations, events, and their relationships.
6. Audit all foreign keys, source IDs, continuity classes, and verification states.

See `docs/DATA_DICTIONARY.md`, `docs/INGESTION_PROTOCOL.md`, and `docs/RELATIONSHIP_MODEL.md`.

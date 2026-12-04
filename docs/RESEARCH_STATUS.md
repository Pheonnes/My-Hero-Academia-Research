# Research Status and Next Work

**Last updated:** 2026-12-03  
**Overall status:** INCOMPLETE

## Research inputs and tool policy

| Workstream | Status | Handling |
|---|---|---|
| Anime seasons, episode inventory, arcs, films, OVAs, specials | Legacy research report exists; verification/integration outstanding | Treat as leads only; independently validate |
| Character catalogue and Quirk development | Legacy research report exists; verification/integration outstanding | Treat as leads only; independently validate |
| Geography, locations, organizations, institutions, and worldbuilding | Legacy research was queued but not completed | Excluded from active workflow |

**Tool-cost decision:** TinyFish is discontinued for this project at the user's direction because it is not free. Do not poll the queued geography job or launch new TinyFish work. Continue with ChatGPT research, official public sources, and the existing GitHub repository.

## Documentation committed

- `README.md`: objective, scope, source-of-truth rules, quality gates, research baseline.
- `docs/ENTITY_MODEL.md`: normalized entity model, junction tables, claim/provenance fields, controlled vocabularies.
- `docs/SOURCE_REGISTER.md`: initial official, secondary, fan-maintained, and reporting resource catalogue plus evidence policy.
- `docs/DATA_DICTIONARY.md`: entity fields and shared data conventions.
- `docs/CONTINUITY_MATRIX.md`: continuity classes and separation rules.
- `docs/INGESTION_PROTOCOL.md`: evidence-first research and ingestion workflow.
- `docs/UNIVERSE_FOUNDATION.md`: setting and worldbuilding domains.
- `docs/QUIRK_SYSTEM_FRAMEWORK.md`: Quirk lifecycle, evidence distinctions, and unknown handling.
- `docs/CATALOG_INDEX.md`: catalogue navigation and initial research queues.
- `docs/RELATIONSHIP_MODEL.md`: normalized relationship tables and integrity rules.

## Structured data created

| File | Current state |
|---|---|
| `data/characters.csv` | Six seed records; explicitly UNVERIFIED |
| `data/quirks.csv` | Header only |
| `data/episodes.csv` | Header only |
| `data/arcs.csv` | Header only |
| `data/locations.csv` | Header only |
| `data/organizations.csv` | Header only |
| `data/events.csv` | Header only |
| `data/sources.csv` | One initial official-source record; partially verified |
| `data/claims.csv` | Header only |
| `data/character_quirk_links.csv` | Header only |
| `data/character_organization_links.csv` | Header only |
| `data/episode_arc_links.csv` | Header only |
| `data/character_appearances.csv` | Header only |

All tables remain INCOMPLETE. Header creation is not evidence of populated or verified content.

## Immediate next actions

1. Validate the existing character seed CSV format and audit its six records against official anime character pages.
2. Build a primary-source-backed episode register, keeping season numbering, overall numbering, broadcast date, regular episode, recap, and special distinct.
3. Treat the 2026 post-finale special as a separate format until an official episode catalogue establishes its classification and numbering.
4. Populate Quirk records only alongside character-to-Quirk relationships and lifecycle claims with exact episode locators.
5. Build location and organization records from official episode and character sources; use event links for chronology.
6. Add claim-level evidence and source IDs before marking records VERIFIED.
7. Run validation for duplicate IDs, missing source locators, malformed CSV rows, continuity leakage, and contradictory statuses.

## Known quality risks

- Legacy reports synthesize mixed source quality. Fan wikis and commentary are leads, not final authority.
- Arc names/boundaries are often editorial.
- Anime, manga, guidebook, film, OVA, spin-off, and post-finale special continuity must not be conflated.
- Quirk manifestation age is not specified for most characters.
- First appearance, first use, first explanation, manifestation, awakening, transfer, and restoration are distinct events.
- Season and global episode numbering must be kept as separate fields.

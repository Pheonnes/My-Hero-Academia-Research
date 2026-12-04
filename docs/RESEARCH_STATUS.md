# Research Status and Next Work

**Last updated:** 2026-12-03  
**Overall status:** INCOMPLETE

## Research inputs and tool policy

| Workstream | Status | Handling |
|---|---|---|
| Anime seasons, episode inventory, arcs, films, OVAs, specials | Two official episode records entered; full inventory not yet integrated | Verify each installment and format separately |
| Character catalogue and Quirk development | Initial Class 1-A and main-character foundation entered | Continue profile audit, chronology, and lifecycle evidence |
| Geography, locations, organizations, institutions, and worldbuilding | Foundation documentation exists; structured records still sparse | Populate only from official, locatable evidence |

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

## Structured data snapshot

| File | Records | Current state |
|---|---:|---|
| `data/sources.csv` | 26 | Official anime-site sources registered |
| `data/characters.csv` | 21 | 20 Class 1-A students plus All Might; records are PARTIALLY_VERIFIED |
| `data/quirks.csv` | 19 | One For All plus 18 named Quirk records; most English localizations remain unverified |
| `data/episodes.csv` | 2 | Episode No.1 and post-finale No.170+1 More only; not a complete episode list |
| `data/organizations.csv` | 1 | U.A. High School foundation record |
| `data/character_quirk_links.csv` | 20 | Character-to-Quirk links; Hagakure's Quirk link is intentionally absent pending profile verification |
| `data/character_organization_links.csv` | 20 | Class 1-A student links to U.A. High School |
| `data/claims.csv` | 44 | Claim-level source and locator entries |
| `data/arcs.csv` | 0 | Header/schema only |
| `data/locations.csv` | 0 | Header/schema only |
| `data/events.csv` | 0 | Header/schema only |
| `data/episode_arc_links.csv` | 0 | Header/schema only |
| `data/character_appearances.csv` | 0 | Header/schema only |

## Validation performed

Latest integrity pass found:
- No malformed CSV rows in the audited tables.
- No duplicate entity IDs in the audited entity tables.
- No broken character–Quirk or character–organization foreign keys.
- No missing source IDs in character, Quirk, or claim rows.

Integrity validation does not mean the entire catalogue is complete. Character and Quirk records remain PARTIALLY_VERIFIED where English display names, full histories, first appearances, or exact anime-scene locators have not been independently checked.

## Immediate next actions

1. Audit the English localization and identity mapping of names, aliases, and Quirk labels against official English-language sources.
2. Build the full episode register from official episode archive pages, including every season, finale, recap, OVA, and special with separate format classifications.
3. Add first-appearance episode IDs and exact scene locators to character records only after reviewing the episode itself.
4. Split One For All into its core mechanism, holder sequence, and inherited component Quirks; keep the transfer function distinct from later accumulated Quirks.
5. Populate organization, location, and event registries with official sources and evidence-backed relationships.
6. Establish arc boundaries with explicit attribution; do not present community arc labels as official.
7. Add claim-level evidence before promoting partial records to VERIFIED.

## Known quality risks

- Official profile pages provide current summaries, not necessarily a complete chronological account.
- Arc names/boundaries are often editorial.
- Anime, manga, guidebook, film, OVA, spin-off, and post-finale special continuity must not be conflated.
- Quirk manifestation age is not specified for most characters.
- First appearance, first use, first explanation, manifestation, awakening, transfer, and restoration are distinct events.
- The official site labels the post-finale installment `No.170+1 More`; it is kept separate from regular numbered episodes.
- Japanese Quirk names are retained where English localization has not been validated; no unofficial translation is represented as official.

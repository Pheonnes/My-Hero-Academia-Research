# Research Status and Next Work

**Last updated:** 2026-12-03  
**Overall status:** INCOMPLETE

## Completed research inputs

| Workstream | Status | Report |
|---|---|---|
| Anime seasons, episode inventory, arcs, films, OVAs, specials | Research report complete; verification/integration outstanding | https://agent.tinyfish.ai/research/01a23e8c-fb3f-7272-99a7-06b7b4c4af07 |
| Character catalogue and Quirk development | Research report complete; verification/integration outstanding | https://agent.tinyfish.ai/research/01a23e8d-0160-774b-882a-cc62027714be |
| Geography, locations, organizations, institutions, and worldbuilding systems | Research queued; awaiting report | https://agent.tinyfish.ai/research/01a23e99-e917-738e-8e5e-f49c2de63ce8 |

## Documentation committed

- `README.md`: objective, scope, source-of-truth rules, quality gates, research baseline.
- `docs/ENTITY_MODEL.md`: normalized entity model, junction tables, claim/provenance fields, controlled vocabularies.
- `docs/SOURCE_REGISTER.md`: initial official, secondary, fan-maintained, and reporting resource catalogue plus evidence policy.

## Dataset schema plans drafted (not yet populated)

- Characters: identity, aliases, affiliation, status, anime debut, Quirk, manifestation evidence, milestones, sources/confidence, anime-canon filter.
- Quirks: Quirk ID/name, holder ID, category, ability, limitations, anime debut, milestones/manifestation, transfer/inheritance, sources, confidence.
- Episodes/arcs: global episode number, title, season, editorial arc label, air date, chapter mapping, events, linked entity IDs, continuity, sources.
- Locations: name, aliases, type, parent geography, first appearance, seasons/arcs, associated entities, events/status, continuity, evidence.
- Organizations: name, type, purpose, notable members, first anime appearance, status, aliases, continuity, sources, confidence.
- Sources/evidence: URL, title, publisher/type, publication/retrieval dates, continuity, reliability, linked entities/claims, locator, verification state.

These are planning artifacts, not populated or verified datasets. Dataset filling may incur per-row research usage; do not launch bulk population until scope and row count are intentionally selected.

## Immediate next actions

1. Integrate the geography/worldbuilding report when ready.
2. Verify episode/arc boundaries against official episode pages and reputable episode databases.
3. Split One For All into a core Quirk record, holder history, and six inherited Quirk records plus Yoichi's transfer mechanism, preserving the alternative counting convention as a note.
4. Audit each character's manifestation and awakening claims against exact anime episodes; use UNKNOWN where not stated.
5. Build location and organization registries, then link them to episodes/events.
6. Add claim-level citations and record disputes rather than copying report prose wholesale.
7. Populate tables in manageable batches and run validation for duplicate IDs, missing source locators, continuity leakage, and contradictory statuses.

## Known quality risks

- Research reports synthesize mixed source quality. Fan wikis and commentary are leads, not final authority.
- Arc names/boundaries are often editorial.
- Anime, manga, guidebook, film, OVA, and post-finale special continuity must not be conflated.
- Quirk manifestation age is not specified for most characters.
- First appearance, first use, first explanation, manifestation, awakening, transfer, and restoration are distinct events.
- Season and global episode numbering must be kept as separate fields.

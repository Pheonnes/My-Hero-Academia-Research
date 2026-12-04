# Evidence-First Ingestion Protocol

**Status:** INCOMPLETE

## Workflow

1. Capture source title, creator/publisher, URL, source class, publication date, access date, and locator.
2. Extract atomic claims: one checkable assertion per claim record.
3. Attach evidence with a precise locator: episode, timestamp, chapter, page, scene, or dated statement.
4. Classify continuity using CONTINUITY_MATRIX.md.
5. Mark verification: UNVERIFIED, PARTIALLY_VERIFIED, VERIFIED, DISPUTED, or REJECTED.
6. Record uncertainty. Use UNKNOWN when a fact is unstated or unestablished. Do not infer ages, dates, motives, relationships, or chronology from appearance alone.
7. Check existing records for duplicates. Add competing claims rather than overwriting history.
8. Confirm entity IDs and relationship direction before creating links.
9. Commit changes with a dated change-log entry and update research status.
10. Audit a sample of new records against primary material before marking a batch complete.

## Claim record minimum fields

| Field | Requirement |
|---|---|
| claim_id | Stable unique identifier |
| subject_id | Entity or event concerned |
| predicate | Atomic fact or relationship |
| object_value | Entity ID or literal value |
| continuity_class | Required |
| source_id | Required |
| locator | Required for verification |
| verification_status | Required |
| confidence | HIGH / MEDIUM / LOW |
| notes | Qualification, ambiguity, or dispute |

## Quirk event distinctions

Never collapse these into a single Quirk-origin field:
- first known manifestation;
- first observed use;
- first named or explained;
- first documented training;
- technique development;
- awakening or transformation;
- transfer, inheritance, duplication, modification, suppression, loss, or restoration.

For each event, record event type, character, Quirk, date/age if explicitly stated, source, locator, continuity, and confidence. If age or date is unstated, set it to UNKNOWN.

## Source hierarchy

1. Relevant anime episode or official production material for anime facts.
2. Official manga publication for manga-specific facts.
3. Official film/OVA/special release material for those works.
4. Official guidebooks and creator/staff interviews, with edition/date/page or publication locator.
5. Reputable reporting and databases for discovery and corroboration.
6. Fan wikis and community pages for discovery only; verify against primary material.

The hierarchy is context-dependent. A manga source cannot silently prove an anime-only detail, and guidebook claims retain their own source class.

## Batch completion gate

Mark a batch COMPLETE only when every record has a stable ID, every factual claim has provenance and a locator, continuity is explicit, unknowns are not guessed, duplicates are reconciled, conflicts are preserved, a sample audit passes, and status/change log are updated. Otherwise mark INCOMPLETE and list the blocking gaps.

# Relationship Model

## Purpose
This document defines link tables used to connect canonical entities without duplicating their records. Each relationship is a separate, sourceable assertion and may vary by continuity or chronology.

## Core rules
- Use stable IDs from the entity table; never use display names as foreign keys.
- One row represents one relationship over a defined scope or interval.
- Use explicit relationship types. Do not infer membership, ownership, inheritance, or participation from proximity in a scene.
- Use event IDs for temporal changes when an exact date is unavailable.
- Preserve contradictory or continuity-specific relationships as separate rows with distinct continuity classes and evidence.
- A blank field means not yet researched; use UNKNOWN only when research establishes that the canon does not specify the value.
- Every populated relationship requires source IDs and a verification state.

## Initial link tables
| File | Relationship represented |
|---|---|
| `character_quirk_links.csv` | Character-to-Quirk association, including inherited, transferred, copied, or temporary access |
| `character_organization_links.csv` | Membership, employment, enrollment, leadership, or affiliation |
| `episode_arc_links.csv` | Editorial or official grouping of episodes into arcs |
| `character_appearances.csv` | Character appearance in an episode, including cameo, flashback, voice-only, or archival appearance |

## Relationship type vocabularies
### Character–Quirk
`NATIVE_USER`, `INHERITED`, `TRANSFERRED_TO`, `TRANSFERRED_FROM`, `COPIED`, `TEMPORARY_ACCESS`, `ARTIFICIAL`, `OTHER`, `UNKNOWN`.

### Character–organization
`STUDENT`, `GRADUATE`, `EMPLOYEE`, `HERO_AFFILIATE`, `MEMBER`, `FOUNDER`, `LEADER`, `CONTRACTOR`, `OTHER`, `UNKNOWN`.

### Episode–arc
`PRIMARY`, `OVERLAP`, `PROLOGUE`, `EPILOGUE`, `SPECIAL_GROUPING`, `DISPUTED`.

### Appearance
`ON_SCREEN`, `VOICE_ONLY`, `FLASHBACK`, `CAMEO`, `PHOTO_OR_RECORDING`, `MENTION_ONLY`, `OTHER`.

## Temporal handling
- `valid_from_event_id` and `valid_to_event_id` describe relationship intervals where applicable.
- Do not invent calendar dates from relative chronology.
- Distinguish a character's first appearance in the entire franchise from first appearance in a specific continuity.
- For arc membership, record source and boundary confidence; fan/community labels must not be represented as official unless an official source explicitly uses them.

## Integrity checks
1. Every foreign key resolves to an existing entity ID.
2. Every relationship has a continuity class.
3. No relationship is treated as universal if it applies only to one continuity.
4. Conflicting claims remain traceable to their own sources.
5. Rows marked `VERIFIED` have a precise source locator, not merely a general homepage.

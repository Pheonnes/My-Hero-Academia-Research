# Research Status and Next Work

**Last updated:** 2026-12-03  
**Overall status:** INCOMPLETE

## Research inputs and tool policy

| Workstream | Status | Handling |
|---|---|---|
| Anime seasons, episode inventory, arcs, films, OVAs, specials | Official archive structure and partial number-range coverage audited; episode-by-episode ingestion remains incomplete | Use archive audit as a coverage map, then ingest individual episode pages with metadata and locators |
| Character catalogue and Quirk development | Initial Class 1-A and main-character foundation entered | Expand to faculty, pro heroes, villains, and lifecycle evidence without re-auditing completed profile facts |
| Geography, locations, organizations, institutions, and worldbuilding | Foundation documentation exists; structured records still sparse | Populate only from official, locatable evidence |

**Tool-cost decision:** TinyFish is discontinued for this project at the user's direction because it is not free. Do not poll the queued geography job or launch new TinyFish work. Continue with ChatGPT research, official public sources, and the existing GitHub repository.

## Documentation committed

- Core project docs: README, entity model, source register, data dictionary, continuity matrix, ingestion protocol, universe foundation, Quirk framework, catalogue index, relationship model.
- `data/episode_archive_audit.csv`: official archive pages and their observed episode-number coverage, overlap, and separately listed specials.

## Structured data snapshot

| File | Records | Current state |
|---|---:|---|
| `data/sources.csv` | 37 | Official anime-site sources registered |
| `data/episode_archive_audit.csv` | 11 | Archive coverage observations; not an episode inventory |
| `data/characters.csv` | 21 | 20 Class 1-A students plus All Might; records are PARTIALLY_VERIFIED |
| `data/quirks.csv` | 19 | One For All plus 18 named Quirk records |
| `data/episodes.csv` | 2 | Episode No.1 and post-finale No.170+1 More only; not a complete episode list |
| `data/organizations.csv` | 1 | U.A. High School foundation record |
| `data/character_quirk_links.csv` | 20 | Character-to-Quirk links; Hagakure's Quirk link remains pending profile verification |
| `data/character_organization_links.csv` | 20 | Class 1-A student links to U.A. High School |
| `data/claims.csv` | 44 | Claim-level evidence rows |
| `data/arcs.csv` | 0 | Header/schema only |
| `data/locations.csv` | 0 | Header/schema only |
| `data/events.csv` | 0 | Header/schema only |
| `data/episode_arc_links.csv` | 0 | Header/schema only |
| `data/character_appearances.csv` | 0 | Header/schema only |

## Episode archive findings

- The official site has an episode index, season-specific archives, a FINAL SEASON archive, a separately listed `No.170+1 More`, and a separately labelled short `I am a hero too`.
- Audited archive listings cover regular episode ranges 1–95 and 139–170, with overlapping page coverage for episodes 6–13. The range 96–138 is not yet represented in this audit and must not be treated as verified by omission.
- The archive audit records page-level observations only. It does not claim that every episode page, title, broadcast date, synopsis, or format has been checked.
- The official site lists episode 170 as the final numbered episode; `No.170+1 More` is kept separate.

## Validation and quality boundaries

Previous integrity pass found no malformed CSV rows in audited tables, duplicate entity IDs, broken character–Quirk or character–organization foreign keys, or missing source IDs in character, Quirk, and claim rows. The new archive audit is a coverage register, not evidence that the full episode inventory is complete.

## Next actions (non-redundant)

1. Audit the missing official archive span 96–138 and reconcile all season page ranges before episode ingestion.
2. Ingest episode records in bounded batches from individual official episode pages, preserving original titles and dates and leaving unsupported fields blank.
3. Identify the official detail page and release metadata for `I am a hero too`; retain its short-special classification.
4. Expand the character catalogue into faculty/staff and professional heroes using individual official profile pages; do not repeat already completed Class 1-A profile extraction.
5. Populate locations and organizations from episode-level locators, then link only where a source supports the relationship.
6. Establish arc boundaries with explicit attribution; do not present community arc labels as official.

## Known quality risks

- Archive index pages are not substitutes for individual episode detail pages.
- Anime, manga, guidebook, film, OVA, spin-off, short, recap, and post-finale special continuity must not be conflated.
- Arc names/boundaries may be editorial.
- Quirk manifestation age, first appearance, first use, first explanation, awakening, transfer, and restoration are distinct data points.
- Japanese Quirk names remain where official English localization has not been validated.

# My Hero Academia Research Database

**Project status: INCOMPLETE**  
**Primary scope:** the *My Hero Academia* television anime, through its final season. Official specials, OVAs, films, manga-only material, and supplementary books are tracked separately.

## Objective

Build a durable, queryable, evidence-backed reference database for the *My Hero Academia* universe. The database should support reliable retrieval and cross-reference of characters, Quirks, Quirk histories, episodes, arcs, locations, organizations, relationships, events, and source evidence.

## Governance and infrastructure

This project adopts the [Universal Research Governance Protocol](https://github.com/Pheonnes/universal-research-governance/blob/main/UNIVERSAL-RESEARCH-GOVERNANCE-PROTOCOL.md) without replacing its anime-first continuity, entity model, or evidence rules. See [Research Governance](docs/RESEARCH_GOVERNANCE.md), [Infrastructure Register](docs/INFRASTRUCTURE_REGISTER.md), and [Research Queue](docs/RESEARCH_QUEUE.md).

GitHub is the sole canonical home for finalized project knowledge. The existing Dropbox project root is the supporting evidence archive; it is not a competing database.

## Automation

The [30-minute research source monitor](data/research-monitor/README.md) tracks changes to configured primary and secondary sources. Detected changes are unreviewed leads and are not automatically treated as canon. Schedule configuration and successful workflow executions are tracked separately in [Infrastructure Register](docs/INFRASTRUCTURE_REGISTER.md).

## Source-of-truth rules

1. The anime is the primary continuity for the core database.
2. Manga-only or supplementary material must be explicitly labeled; never silently merge it into anime continuity.
3. Prefer primary official sources for official names, credits, release details, and published character information.
4. Use episode evidence for anime events, first appearances, first uses, and on-screen development.
5. Secondary databases and fan wikis are discovery and cross-reference aids, not automatic canon authority.
6. Record facts as atomic claims with evidence, source type, continuity, confidence, and verification status.
7. Distinguish first appearance, first Quirk use, first explanation, original manifestation, training milestone, awakening, transfer, modification, and loss.
8. Use `UNKNOWN` when canon does not specify a fact. Do not infer manifestation age from a character's first appearance or first observed use.
9. Preserve contradictory claims and competing arc boundaries in the evidence log; do not silently resolve them.
10. Do not delete source records or historical claims. Supersede them with an audit entry.

## Core entity model

- Character
- Quirk
- QuirkHolder / QuirkOwnership (many-to-many, time-bounded)
- QuirkEvent (manifestation, transfer, awakening, training, modification, loss)
- Episode
- Arc (editorial label; boundary source required)
- Location
- Organization
- Relationship
- Event
- Appearance (entity-to-episode/special/film junction)
- Source
- Claim (atomic evidence-backed assertion)
- Continuity / AdaptationStatus

See [docs/ENTITY_MODEL.md](docs/ENTITY_MODEL.md) and [docs/SOURCE_REGISTER.md](docs/SOURCE_REGISTER.md).

## Research baseline

Two completed research reports are available:

- [Anime chronology and arc inventory](https://agent.tinyfish.ai/research/01a23e8c-fb3f-7272-99a7-06b7b4c4af07)
- [Character and Quirk development catalogue](https://agent.tinyfish.ai/research/01a23e8d-0160-774b-882a-cc62027714be)

These reports are research inputs, not unquestionable canon. Each imported claim must be checked against its cited source and assigned a continuity label and confidence.

## Current known research gaps

- Exact Quirk manifestation ages are undisclosed for most characters.
- Some unlock events are known only to an arc or season, not an exact episode.
- Some character outcomes and epilogue details are sourced from supplementary manga or post-finale specials rather than the original TV run.
- Arc boundaries vary among reference sources; arc labels are often editorial rather than official.
- Some English Quirk names and translations vary.
- Character, location, organization, and event coverage is not yet exhaustive.
- Every report claim has not yet been independently verified against its cited source.

## Suggested ingestion workflow

1. Capture the source record and its source class.
2. Extract one claim at a time.
3. Assign entity IDs and continuity scope.
4. Record exact episode/chapter/special locator where possible.
5. Grade confidence and verification state.
6. Check for conflicts with existing claims.
7. Add or update entity records only after claim review.
8. Add a dated audit entry for material changes.

## Status vocabulary

- **INCOMPLETE:** research, verification, or integration remains outstanding.
- **COMPLETE:** the defined scope has been checked against the stated acceptance criteria.

Do not mark the whole project complete merely because a report or one dataset has finished.

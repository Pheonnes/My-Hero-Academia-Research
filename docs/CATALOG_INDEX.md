# Catalogue Index

**Status:** INCOMPLETE  
**Purpose:** Navigation map for the structured research database.

## Governance and operations

| Module | File/path | Status |
|---|---|---|
| Project governance | docs/RESEARCH_GOVERNANCE.md | Universal standard adopted; project-specific evidence and continuity rules retained |
| Infrastructure register | docs/INFRASTRUCTURE_REGISTER.md | GitHub and Dropbox identities verified; scheduled-run confirmation pending |
| Outstanding research queue | docs/RESEARCH_QUEUE.md | Active prioritized queue |
| Research status | docs/RESEARCH_STATUS.md | Active project log |
| Change history | docs/CHANGE_HISTORY.md | Duplicate-ID reconciliation and revision notes |
| Source monitor | data/research-monitor/ | 15-minute workflow configured; concurrency guard, latest-main checkout and append-only log union merge added; eight successful push-triggered runs, five failures and one cancellation (all push-triggered); scheduled run pending |

## Catalogue modules

| Module | File/path | Status |
|---|---|---|
| Project overview | README.md | Foundation created |
| Entity model | docs/ENTITY_MODEL.md | Foundation created |
| Source register | docs/SOURCE_REGISTER.md | Initial register; ongoing validation |
| Data dictionary | docs/DATA_DICTIONARY.md | Foundation created |
| Continuity matrix | docs/CONTINUITY_MATRIX.md | Foundation created |
| Ingestion protocol | docs/INGESTION_PROTOCOL.md | Foundation created |
| Universe foundation | docs/UNIVERSE_FOUNDATION.md | Foundation created |
| Quirk framework | docs/QUIRK_SYSTEM_FRAMEWORK.md | Foundation created |
| Relationship model | docs/RELATIONSHIP_MODEL.md | Foundation created |
| Characters | data/characters.csv | 21 records; partially verified |
| Quirks | data/quirks.csv | 19 records; partially verified |
| Episodes | data/episodes.csv | 43 records; incomplete |
| Episode archive audit | data/episode_archive_audit.csv | 13 archive coverage observations |
| Arcs | data/arcs.csv | Header/schema only |
| Locations | data/locations.csv | Header/schema only |
| Organizations | data/organizations.csv | 1 U.A. High School record |
| Events/timeline | data/events.csv | Header/schema only |
| Sources | data/sources.csv | 82 source records |
| Claims | data/claims.csv | 164 claim-level evidence rows |
| Revision archive | data/record_revision_archive.jsonl | Reconciliation audit pointer; see docs/CHANGE_HISTORY.md |
| Character–Quirk links | data/character_quirk_links.csv | 20 links |
| Character–organization links | data/character_organization_links.csv | 20 Class 1-A to U.A. links |
| Episode–arc links | data/episode_arc_links.csv | Header/schema only |
| Character appearances | data/character_appearances.csv | Header/schema only |

## Episode coverage

The official numbered TV episode archive is reconciled from No.1 through No.170 across the season and legacy archives. This is archive-listing coverage, not a claim that every episode detail page has been ingested. Individual detail records currently include No.1–37, No.96, No.112, No.113, No.121, No.138, and the separately listed post-finale No.170+1 More special. MHA-EP-001 through MHA-EP-004 covered Season 1 No.2–13; MHA-EP-005 covered Season 2 No.14–17; MHA-EP-006 covered No.18–19; MHA-EP-007 audited No.20–23; MHA-EP-008 covered No.24–27; MHA-EP-009 covered No.28–29; MHA-EP-010 covered No.30–31; MHA-EP-011 covered No.32–33; MHA-EP-012 covered No.34–35; MHA-EP-013 covered No.36–37. Episode No.10 has a documented official-page date anomaly; see CHANGE_HISTORY.md.

The official site also lists the short `I am a hero too` separately. Specials and short-form works remain outside the numbered TV sequence unless the official source explicitly classifies them otherwise.

## Populated foundation scope

- Character seeds cover the twenty students listed under the official U.A. High School Class 1-A category, plus All Might.
- Quirk records cover One For All and eighteen named Quirks with official profile support. Japanese source names are retained when English localization has not been audited.
- Relationship tables link the twenty Class 1-A students to U.A. High School and link twenty characters to Quirks. Toru Hagakure's Quirk relationship remains unpopulated pending profile verification.
- Archive audit observations are preserved in a separate control table; duplicate archive listings are not treated as additional episodes.

## Research queues

The active work queue is [docs/RESEARCH_QUEUE.md](RESEARCH_QUEUE.md). Candidate subjects are research targets, not verified claims of completeness or geographic precision.

### Character candidates
- U.A. faculty and staff: Shota Aizawa, Hizashi Yamada, Nemuri Kayama, Nezu, Chiyo Shuzenji.
- Professional heroes: Endeavor, Hawks, Best Jeanist, Mirko, Edgeshot, Gran Torino, Sir Nighteye, Fat Gum.
- Villain and antagonist network: Tomura Shigaraki, All For One, Himiko Toga, Dabi, Spinner, Twice, Mr. Compress, Kurogiri, Stain, Overhaul.

### Organization candidates
- Shiketsu High School; Ketsubutsu Academy; Hero Public Safety Commission; professional hero agencies; police institutions; League of Villains; Meta Liberation Army; Paranormal Liberation Front; Shie Hassaikai; Tartarus.

### Location candidates
- U.A. High School campus and training facilities; Hosu City; Kamino; Deika City; Jaku City; Gunga Mountain Villa; Tartarus; other named cities, districts, agencies, hospitals, schools, battlefields, and recurring buildings.

## ID conventions

- Characters: CHAR-0001
- Quirks: QUIRK-0001
- Episodes: EP-S01-001
- Arcs: ARC-0001
- Locations: LOC-0001
- Organizations: ORG-0001
- Events: EVT-0001
- Sources: SRC-0001
- Claims: CLAIM-0001
- Archive audits: AUD-0001

Never reuse an ID. Maintain a registry before bulk ingestion.

## Data population rule

Do not create a fully populated record from memory alone. Every verified fact requires a source ID and exact locator. Relationship tables use stable entity IDs and require evidence independently of the linked entities.

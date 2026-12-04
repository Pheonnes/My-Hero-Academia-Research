# Catalogue Index

**Status:** INCOMPLETE  
**Purpose:** Navigation map for the structured research database.

## Catalogue modules

| Module | File/path | Status |
|---|---|---|
| Project overview | README.md | Foundation created |
| Entity model | docs/ENTITY_MODEL.md | Foundation created |
| Source register | docs/SOURCE_REGISTER.md | 37 official anime-site sources; validation ongoing |
| Research status | docs/RESEARCH_STATUS.md | Active project log |
| Data dictionary | docs/DATA_DICTIONARY.md | Foundation created |
| Continuity matrix | docs/CONTINUITY_MATRIX.md | Foundation created |
| Ingestion protocol | docs/INGESTION_PROTOCOL.md | Foundation created |
| Universe foundation | docs/UNIVERSE_FOUNDATION.md | Foundation created |
| Quirk framework | docs/QUIRK_SYSTEM_FRAMEWORK.md | Foundation created |
| Relationship model | docs/RELATIONSHIP_MODEL.md | Foundation created |
| Characters | data/characters.csv | 21 records; partially verified |
| Quirks | data/quirks.csv | 19 records; partially verified |
| Episodes | data/episodes.csv | 2 records; incomplete |
| Episode archive audit | data/episode_archive_audit.csv | 11 page-level coverage observations; not an episode inventory |
| Arcs | data/arcs.csv | Header/schema only |
| Locations | data/locations.csv | Header/schema only |
| Organizations | data/organizations.csv | 1 U.A. High School record |
| Events/timeline | data/events.csv | Header/schema only |
| Sources | data/sources.csv | 37 official anime-site sources |
| Claims | data/claims.csv | 44 evidence-backed claim rows |
| Character–Quirk links | data/character_quirk_links.csv | 20 links |
| Character–organization links | data/character_organization_links.csv | 20 Class 1-A to U.A. links |
| Episode–arc links | data/episode_arc_links.csv | Header/schema only |
| Character appearances | data/character_appearances.csv | Header/schema only |

## Populated foundation scope

- Character seeds cover the twenty students listed under the official U.A. High School Class 1-A category, plus All Might.
- Quirk records cover One For All and eighteen named Quirks with official profile support. Japanese source names are retained when English localization has not been audited.
- Relationship tables link the twenty Class 1-A students to U.A. High School and link twenty characters to Quirks. Toru Hagakure's Quirk relationship remains unpopulated pending profile verification.
- Episode seeds cover Episode 1 and the separately labelled post-finale installment `No.170+1 More`; the episode register is not complete.
- The archive audit records observed coverage from official archive pages, including overlap and the separate short/special categories. It is not a substitute for individual episode records.

## Next queues

### Characters
- U.A. faculty and staff: Shota Aizawa, Hizashi Yamada, Nemuri Kayama, Nezu, Chiyo Shuzenji.
- Professional heroes: Endeavor, Hawks, Best Jeanist, Mirko, Edgeshot, Gran Torino, Sir Nighteye, Fat Gum.
- Villain and antagonist network: Tomura Shigaraki, All For One, Himiko Toga, Dabi, Spinner, Twice, Mr. Compress, Kurogiri, Stain, Overhaul.
- Families, historical figures, former Quirk holders, and post-finale characters.

### Organizations
- Shiketsu High School
- Ketsubutsu Academy
- Hero Public Safety Commission
- Professional hero agencies
- Police institutions
- League of Villains
- Meta Liberation Army
- Paranormal Liberation Front
- Shie Hassaikai
- Tartarus

### Locations
- U.A. High School campus and training facilities
- Hosu City, Kamino, Deika City, Jaku City
- Gunga Mountain Villa, Tartarus
- Other named cities, districts, agencies, hospitals, schools, battlefields, and recurring buildings

Candidate queues are research targets, not verified claims of completeness or geographic precision.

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

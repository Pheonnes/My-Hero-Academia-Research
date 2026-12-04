# Catalogue Index

**Status:** INCOMPLETE  
**Purpose:** Navigation map for the structured research database.

## Catalogue modules

| Module | File/path | Status |
|---|---|---|
| Project overview | README.md | Foundation created |
| Entity model | docs/ENTITY_MODEL.md | Foundation created |
| Source register | docs/SOURCE_REGISTER.md | Initial register; validation ongoing |
| Research status | docs/RESEARCH_STATUS.md | Active project log |
| Data dictionary | docs/DATA_DICTIONARY.md | Foundation created |
| Continuity matrix | docs/CONTINUITY_MATRIX.md | Foundation created |
| Ingestion protocol | docs/INGESTION_PROTOCOL.md | Foundation created |
| Universe foundation | docs/UNIVERSE_FOUNDATION.md | Foundation created |
| Quirk framework | docs/QUIRK_SYSTEM_FRAMEWORK.md | Foundation created |
| Relationship model | docs/RELATIONSHIP_MODEL.md | Foundation created |
| Characters | data/characters.csv | Six research seeds; all UNVERIFIED |
| Quirks | data/quirks.csv | Header/schema created; no records |
| Episodes | data/episodes.csv | Header/schema created; no records |
| Arcs | data/arcs.csv | Header/schema created; no records |
| Locations | data/locations.csv | Header/schema created; no records |
| Organizations | data/organizations.csv | Header/schema created; no records |
| Events/timeline | data/events.csv | Header/schema created; no records |
| Sources | data/sources.csv | Initial source record; partial verification |
| Claims | data/claims.csv | Header/schema created; no claims entered |
| Character–Quirk links | data/character_quirk_links.csv | Header/schema created |
| Character–organization links | data/character_organization_links.csv | Header/schema created |
| Episode–arc links | data/episode_arc_links.csv | Header/schema created |
| Character appearances | data/character_appearances.csv | Header/schema created |

## Starter character queue

Initial priority list for record creation; inclusion here is a research queue, not a complete verified biography.

### Main story leads
- Izuku Midoriya
- All Might (Toshinori Yagi)
- Katsuki Bakugo
- Ochaco Uraraka
- Shoto Todoroki
- Tenya Iida

### U.A. Class 1-A
Create one record for each of the twenty students, then verify spelling, aliases, Quirk name, first appearance, and source locators against official character pages and anime episodes.

### U.A. faculty and staff
- Shota Aizawa
- Hizashi Yamada
- Nemuri Kayama
- Nezu
- Chiyo Shuzenji
- Toshinori Yagi (also represented as All Might; do not create duplicate person records)

### Hero and public-safety network
- Endeavor
- Hawks
- Best Jeanist
- Mirko
- Edgeshot
- Gran Torino
- Sir Nighteye
- Fat Gum

### Villain and antagonist queue
- Tomura Shigaraki
- All For One
- Himiko Toga
- Dabi
- Spinner
- Twice
- Mr. Compress
- Kurogiri
- Stain
- Overhaul

### Family and historical queues
Create records for family members, former Quirk holders, historical figures, and post-finale characters only after locating explicit evidence and assigning continuity.

## Initial organization queue

- U.A. High School
- Shiketsu High School
- Ketsubutsu Academy
- Hero Public Safety Commission
- Professional hero agencies (one record per agency)
- Police institutions
- League of Villains
- Meta Liberation Army
- Paranormal Liberation Front
- Shie Hassaikai
- Tartarus
- Other prisons, hospitals, and support institutions as verified

## Initial location queue

- U.A. High School campus and training facilities
- Hosu City
- Kamino
- Deika City
- Jaku City
- Gunga Mountain Villa
- Tartarus
- Other named cities, districts, agencies, hospitals, schools, battlefields, and recurring buildings

These are candidate entities to verify, not a claim that this list is exhaustive or that every location has a precise mapped position.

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

Never reuse an ID. Maintain a registry before bulk ingestion.

## Data population rule

Do not create a fully populated record from memory alone. Seed names may be queued for research, but verified facts require source IDs and exact locators. Relationship tables use stable entity IDs and require evidence independently of the linked entities.

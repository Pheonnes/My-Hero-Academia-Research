# Data Dictionary

**Status:** INCOMPLETE

## Global conventions

- IDs are stable, machine-readable, and never reused after retirement.
- Store display names separately from IDs. Preserve native-script names, romanization, aliases, and translations as separate fields where useful.
- Dates use ISO 8601 when known, with precision DAY, MONTH, YEAR, APPROXIMATE, or UNKNOWN.
- Unknown, not applicable, disputed, and blank are distinct states. Use UNKNOWN rather than guessing.
- Every record has created_at, updated_at, record_status, and continuity_class.
- Keep source facts separate from project interpretation.

## Core entities

### Character
character_id; name_primary; name_native; aliases; first_appearance_id; character_status; notes. Affiliations and family links are relationship records, not unsupported free text.

### Quirk
quirk_id; name_primary; name_native; quirk_type; description; limitations. Users, inheritance, transfer, and development are separate dated relationship/event records.

### Episode
episode_id; season_number; episode_number; title; localized_titles; release_date; synopsis; adaptation_scope; arc_ids; continuity_class.

### Arc
arc_id; label; alternate_labels; boundary_type (official, editorial, fan-reference, project-defined); start_locator; end_locator; boundary_sources; dispute_notes.

### Location
location_id; name; location_type; parent_location_id; first_appearance_id; associated_entity_ids; status; continuity_class.

### Organization
organization_id; name; organization_type; purpose; headquarters_location_id; status; continuity_class. Memberships are dated relationship records.

### Event
event_id; event_type; event_date; event_order; participant_ids; location_id; consequences; continuity_class.

### Source
source_id; title; creator_or_publisher; source_class; url; publication_date; access_date; locator_scheme; reliability_notes.

### Claim
claim_id; subject_id; predicate; object_value; source_id; locator; verification_status; confidence; dispute_group_id; notes.

## Relationship tables

Use explicit join records for CHARACTER_QUIRK, QUIRK_EVENT, CHARACTER_RELATIONSHIP, CHARACTER_ORGANIZATION, LOCATION_APPEARANCE, ARC_EPISODE, and SOURCE_CLAIM. Each relationship record needs its own evidence and continuity classification.

## Controlled values

- Verification: UNVERIFIED, PARTIALLY_VERIFIED, VERIFIED, DISPUTED, REJECTED.
- Confidence: HIGH, MEDIUM, LOW.
- Record status: ACTIVE, SUPERSEDED, RETIRED.
- Unknown state: UNKNOWN.
- Continuity classes: see CONTINUITY_MATRIX.md.

## Data integrity

A record is not complete merely because descriptive text is filled in. Claims need evidence, relationships must resolve to valid IDs, and uncertainty must remain visible.

# Entity Model and Data Dictionary

## Design principle

Use normalized entities and junction tables. Do not store a character's entire biography in one field or duplicate a Quirk's history inside every episode row. Stable IDs connect records; display names and aliases remain editable.

## Primary entities

| Entity | Stable key | Purpose |
|---|---|---|
| Character | character_id | Person, hero, villain, student, civilian, or historical figure |
| Quirk | quirk_id | A named or described Quirk factor/ability |
| Episode | episode_id | Numbered TV episode; use global episode number plus series identifier |
| Arc | arc_id | Story grouping; explicitly identify editorial/fan/official naming |
| Location | location_id | Physical place, institution, district, or region |
| Organization | organization_id | School, agency, government body, villain group, etc. |
| Event | event_id | Story event with chronology and participants |
| Source | source_id | Official, primary, secondary, reference, or community source |
| Claim | claim_id | Atomic assertion with provenance and verification state |

## Junction and history tables

### Character_Quirk
Fields: character_id, quirk_id, relationship_type, valid_from_event_id, valid_to_event_id, continuity_id, evidence_claim_id.

Use this for holders, inherited Quirks, transferred Quirks, stolen Quirks, temporary access, and multiple Quirk factors. Do not assume one character maps to exactly one Quirk.

### Quirk_Event
Fields: quirk_event_id, quirk_id, character_id, event_type, age_at_event, episode_id, arc_id, description, evidence_claim_id.

Controlled event types:
- manifestation
- first_observed_use
- first_named
- explanation
- training
- technique_development
- awakening
- transfer_in
- transfer_out
- theft
- restoration
- modification
- suppression
- loss

Keep event date/age null or UNKNOWN if not stated. Store the evidence locator separately from the event description.

### Appearance
Fields: appearance_id, entity_type, entity_id, episode_id, special_id, film_id, appearance_type, continuity_id, evidence_claim_id.

### Character_Relationship
Fields: relationship_id, character_id_a, character_id_b, relationship_type, start_event_id, end_event_id, continuity_id, evidence_claim_id.

Relationships may be directional (mentor_of / student_of) or symmetric (sibling, classmate); document the direction rule.

### Arc_Episode
Fields: arc_id, episode_id, sequence_number, boundary_basis, source_id, confidence.

A single episode may be associated with more than one arc label if reference sources disagree. Preserve the competing assignments and source basis.

### Entity_Location / Entity_Organization
Junctions for characters, events, and organizations connected to locations and organizations. Keep dates/episodes and claim references where membership or residence changes.

## Claim and provenance model

Each factual assertion should be stored as an atomic Claim:

- claim_id
- subject_entity_type / subject_entity_id
- predicate
- object_value or object_entity_id
- qualifier (e.g., age, date, status, translation)
- continuity_id
- evidence_type (on_screen, official_profile, official_publication, interview, secondary_reference, fan_reference)
- source_id
- locator (episode, timestamp, chapter, page, section, URL fragment)
- confidence (high / medium / low)
- verification_status (unverified / checked / disputed / superseded)
- checked_at
- notes

A source may support multiple claims. A claim may have multiple sources. Implement Claim_Source if multi-source provenance is needed.

## Controlled vocabularies

### Continuity
- anime_tv
- anime_original
- anime_ova
- anime_special
- anime_film
- manga_main
- manga_bonus
- supplementary_book
- spin_off
- promotional
- disputed

### Source class
- official_primary
- official_publisher
- production_company
- broadcaster_or_streamer
- primary_episode
- official_book
- reputable_reference
- secondary_reporting
- fan_wiki
- community_discussion

### Confidence
- high: directly supported by primary/official source or unambiguous on-screen evidence
- medium: supported by reputable secondary sources or multiple consistent references
- low: indirect, disputed, fan-maintained, inferred, or weakly sourced

Confidence describes the evidence, not whether the claim is important.

## Naming and identity rules

- Keep original Japanese name, official English name, romanization, and aliases in separate fields where possible.
- Preserve translation variants as aliases with locale/source metadata.
- Do not use a hero name as the primary character key.
- A Quirk can have multiple holders; a holder can have multiple Quirks over time.
- A Quirk may be unnamed in the anime. Use a stable internal ID and label it as unnamed rather than inventing a canonical name.

## Timeline rules

- Store in-universe chronology separately from release/broadcast chronology.
- Episode number is not equivalent to story date.
- Flashbacks must be recorded with both the episode containing the flashback and the in-universe event being depicted.
- For a manifestation event, record age only if stated or directly established.
- First appearance, first use, first explanation, and original manifestation are separate fields/events.

## Minimum quality gate before a record is considered verified

1. Stable ID assigned.
2. Continuity assigned.
3. Primary or best available source linked.
4. Locator is specific enough to re-open the evidence.
5. Claim is atomic and does not combine unrelated facts.
6. Confidence and verification state set.
7. Conflicts and unknowns preserved.

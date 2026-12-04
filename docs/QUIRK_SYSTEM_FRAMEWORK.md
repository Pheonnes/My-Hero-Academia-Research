# Quirk System Research Framework

**Status:** INCOMPLETE  
**Purpose:** Build a structured catalogue of Quirks and their lifecycle without flattening distinct powers or inventing rules.

## Core record

Every Quirk record should include:
- quirk_id;
- official name and native-script name, where available;
- known holder(s), represented through relationship records;
- description supported by an exact source locator;
- officially stated classification/type, if any;
- demonstrated capabilities;
- explicit limitations and costs;
- training and technique development;
- inheritance/transfer/duplication/modification events;
- continuity class;
- claim and source references;
- unresolved questions.

## Classification caution

Common descriptive groupings such as emitter, transformation, and mutant/heteromorph may be useful for indexing, but do not apply a category unless the source supports it or the project clearly labels it as an analytical classification. Keep official terminology separate from database tags.

## Quirk lifecycle events

| Event type | Definition | Evidence needed |
|---|---|---|
| MANIFESTATION | First known emergence of the ability | Explicit statement or directly shown first emergence |
| FIRST_OBSERVED_USE | Earliest known use shown or described | Episode/chapter locator |
| NAMED | Quirk name is stated | Exact scene/page |
| EXPLAINED | Ability mechanics are described | Exact scene/page |
| TRAINING | Deliberate practice or instruction | Scene/page and training context |
| TECHNIQUE_DEVELOPMENT | New application or named move | Scene/page |
| AWAKENING | Explicitly identified awakening or supported transformation | Exact evidence; distinguish interpretation |
| TRANSFER | Quirk passes between holders | Transfer event evidence |
| INHERITANCE | Ability or component is inherited | Source explicitly supports inheritance |
| DUPLICATION | Ability is copied/duplicated | Exact mechanism and source |
| MODIFICATION | Ability is altered by an external or internal process | Before/after evidence |
| SUPPRESSION | Ability is blocked or suppressed | Mechanism and duration |
| LOSS | Holder loses access or possession | Explicit event evidence |
| RESTORATION | Access or possession returns | Explicit event evidence |

## One For All and compound abilities

Store the core Quirk as its own entity. Store holders in a separate chronological relationship table. Track component/inherited abilities as distinct Quirk entities or linked ability records when canon identifies them. Do not treat every counting convention as identical: record the source's terminology and preserve alternate interpretations in notes.

## Required unknown handling

Use UNKNOWN for manifestation age/date, transfer details, or mechanics not explicitly established. Distinguish:
- unknown because no source states it;
- not yet researched;
- disputed between sources;
- not applicable.

## Quirk catalogue work queues

1. Main cast and their current/former Quirks.
2. U.A. students and staff.
3. Pro heroes and sidekicks.
4. Villains and villain organizations.
5. Historical figures and former holders.
6. Film/OVA/special-only Quirk users.
7. Spin-off characters, in a separate continuity layer.

## Quality checks

- No Quirk is assigned to a holder solely from a fan wiki entry.
- A character's first appearance is not automatically their Quirk's first manifestation.
- First use shown is not automatically the first use in their life.
- A new move is not automatically an awakening.
- A transfer event does not prove the original holder's manifestation age.
- Every claim has an episode/chapter/page locator and continuity label.

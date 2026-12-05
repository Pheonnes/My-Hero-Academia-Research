# Outstanding Research Queue

**Last updated:** 2026-12-04  
**Overall project status:** INCOMPLETE

This is the active work queue. Check the cited files and existing claims before starting any item. Completed records are not to be re-investigated unless a new contradiction, source revision or explicit coverage gap justifies supplementary research.

## Priority 0 — Governance and evidence controls

| ID | Objective | Status | Acceptance criteria / next action |
|---|---|---|---|
| GOV-001 | Adopt universal governance and document project infrastructure | COMPLETED | Protocol and bootstrap inspected; project governance, infrastructure register and queue integrated; universal infrastructure register updated and verified |
| GOV-002 | Verify scheduled monitor execution | COMPLETED | Confirmed scheduled trigger: workflow run #36 completed successfully on 2026-12-05 00:39 UTC; the 15-minute cron is executing |
| GOV-003 | Establish evidence archive linkage | IN PROGRESS | Inventory Dropbox root and evidence substructure; preserve originals; add exact archive references for evidence actually stored; do not assume the Paper document is a complete evidence archive |
| GOV-004 | Audit monitor source coverage and failures | IN PROGRESS | 20 sources configured (1 primary + 19 secondary); 3 baselines established and 17 pending first-fetch baselines. Continue checking rotation coverage, HTTP failures and source relevance; scheduled execution is now confirmed; continue checking rotation coverage, HTTP failures and source relevance |

### Monitoring leads

| ID | Objective | Status | Acceptance criteria / next action |
|---|---|---|---|
| MON-001 | Review unreviewed source-monitor change leads | QUEUED | Review six UNREVIEWED events: official anime site acdef41415764e409c70; CBR 7d8a8d508704c44d65ee, c49a0964ae1f94443178, a3abde82cc156b7ef074; Screen Rant e725df3cbda961af43e2 and 3cf776893bd6fa313f12. Classify relevance, preserve evidence and update claims only if verified. Generic CBR/Screen Rant homepage changes are low-priority noise; no canon data changed |

## Priority 1 — Complete the episode foundation

| ID | Objective | Status | Acceptance criteria / next action |
|---|---|---|---|
| EP-001 | Ingest official individual episode metadata for regular episodes 1–170 | IN PROGRESS | Existing numbered records: No.1–96, 112, 113, 121, 138 (100 numbered records); the separate post-finale special is also catalogued. MHA-EP-001 through MHA-EP-015 cover No.2–41; MHA-EP-016 covers No.42–47; MHA-EP-017 covers No.48–53; MHA-EP-018 covers No.54–59; MHA-EP-019 covers No.60–65 (Season 3 No.60–63; Season 4 No.64–65); MHA-EP-020 covers No.66–71 (Season 4 episodes 3–8); MHA-EP-021 covers No.72–77 (Season 4 episodes 9–14); MHA-EP-022 covers No.78–83 (Season 4 episodes 15–20); MHA-EP-023 covers No.84–88 (Season 4 episodes 21–25); MHA-EP-024 covers No.89–94 (Season 5 episodes 1–6). No.95 is now ingested as EP-S05-007 with official source SRC-0140 and claims CLAIM-0336–0338. Existing No.96 is also present. Next fill No.97–111, then later gaps |
| EP-002 | Catalogue non-numbered anime works | QUEUED | Separate specials, short works, OVAs, recaps and promotional animations; use official release pages and preserve release-type distinctions |
| EP-003 | Establish arc catalogue and episode mappings | QUEUED | Define each arc as source-attributed editorial or official label; record boundaries only with explicit evidence and keep disagreements visible |

## Priority 2 — Character and Quirk coverage

| ID | Objective | Status | Acceptance criteria / next action |
|---|---|---|---|
| CH-001 | Complete existing Class 1-A profile verification | IN PROGRESS | Review individual official profiles; specifically resolve Toru Hagakure's missing Quirk link from a verified profile; do not duplicate established student records |
| CH-002 | Add U.A. faculty and staff | QUEUED | Create profiles and organization links only from official character pages or locatable episode evidence |
| CH-003 | Add professional heroes | QUEUED | Expand in priority order from official profiles; record agency and affiliation relationships separately |
| CH-004 | Add antagonist and villain organization members | QUEUED | Distinguish aliases, identities, organizations and adaptation timing; preserve manga-only facts as separate continuity |
| CH-005 | Build complete One For All holder and Quirk-event chronology | QUEUED | Use exact primary source locators; distinguish holder, transfer, manifestation, awakening, training and technique development |

## Priority 3 — World structure and timeline

| ID | Objective | Status | Acceptance criteria / next action |
|---|---|---|---|
| WORLD-001 | Populate location catalogue | QUEUED | Source each named location from official episode pages or directly reviewed episode evidence; record Japanese names and disambiguation |
| WORLD-002 | Expand organizations and institutions | QUEUED | Add schools, agencies, government bodies, police, villain groups and prisons with source-backed relationship records |
| WORLD-003 | Populate event and timeline records | QUEUED | Atomic events with chronology, involved entities, episode locator, continuity and evidence |
| WORLD-004 | Build character appearance junctions | QUEUED | Add only after episode-level appearance review; do not infer appearances from broad arc presence |

## Priority 4 — Verification and quality

| ID | Objective | Status | Acceptance criteria / next action |
|---|---|---|---|
| QA-001 | Reconcile source register against structured source rows | QUEUED | Ensure every source has URL, publisher, type, language, retrieval date, reliability notes and supported claims |
| QA-002 | Validate all structured CSV foreign keys and duplicate IDs | COMPLETED | Full 14-table audit rerun after MHA-EP-024 on 2026-12-03: all 14 CSV schemas have consistent row widths; no duplicate primary IDs; no unresolved configured foreign keys, including claim subjects and claim-to-source links. Current counts: 100 episodes, 139 sources, 335 claims, 21 characters, 19 Quirks, 20 character-organization links, 20 character-Quirk links, 13 archive-audit rows, 1 organization. arcs, character appearances, episode-arc links, events and locations remain structurally valid but currently contain zero records; this is a coverage gap, not a schema failure |
| QA-003 | Review claim classifications and confidence | QUEUED | Verify every claim against the source locator; preserve disputed/unknown states and avoid unsupported certainty |
| QA-004 | Audit English localization and name variants | QUEUED | Keep Japanese source names primary until licensed official English form is confirmed |

## Research batch protocol

Every new batch records:
- Unique batch ID and date.
- Objective IDs from this queue.
- Scope, exclusions and completion criteria.
- Existing records inspected before research.
- Sources and locators investigated.
- Atomic claims added or updated.
- Verification classification and confidence.
- Contradictions, unknowns and blocked sources.
- Files integrated and integrity audit result.
- Remaining work and next queue IDs.

A batch is COMPLETED only after integration and audit. New findings about a completed subject are supplementary updates, not a reason to repeat the original investigation.

# Research Governance and Operating Standard

**Adopted:** 2026-12-03  
**Governing standard:** [Universal Research Governance, Knowledge Management & Project Infrastructure Protocol](https://github.com/Pheonnes/universal-research-governance/blob/main/UNIVERSAL-RESEARCH-GOVERNANCE-PROTOCOL.md)  
**Project bootstrap:** [ChatGPT Project Bootstrap](https://github.com/Pheonnes/universal-research-governance/blob/main/CHATGPT-PROJECT-BOOTSTRAP.md)

## Authority and project-specific preservation

This project adopts the universal operating standard for research execution, verification, documentation, cataloging, evidence management, audit, progress reporting, and infrastructure management. The standard governs operations; the My Hero Academia project retains its anime-first scope, continuity lanes, entity model, source hierarchy, Quirk lifecycle distinctions, and existing evidence rules.

- Canonical finalized knowledge: this repository only.
- Supporting original files and evidence archive: the project's existing Dropbox root, `/My Hero Academia Research`.
- Existing Dropbox Paper foundation document remains preserved as a supporting architecture/overview artifact; it does not supersede this repository as canonical database.
- No Notion destination is used. No new repository, Dropbox root, or duplicate database is introduced.
- TinyFish remains discontinued at the user's direction. No paid API or service is required.

## Mandatory research lifecycle

Every scoped objective follows:

1. Define objective, boundaries, dependencies, and acceptance criteria.
2. Inspect existing records and completed work to prevent duplication.
3. Discover authoritative sources and corroborating references.
4. Capture source URL, source type, publication/access dates, exact locator, evidence, and claim-level provenance.
5. Classify findings as CONFIRMED, OFFICIALLY ANNOUNCED, CORROBORATED, OBSERVED, UNVERIFIED, DISPUTED, OUTDATED, or UNKNOWN as appropriate.
6. Document and categorize findings in their existing permanent subject locations.
7. Integrate finalized claims and entity records into the canonical database.
8. Preserve source originals and supporting files in Dropbox when available and appropriate.
9. Audit source coverage, duplicate records, relationships, continuity boundaries, and unresolved matters.
10. Update the research queue, status, and historical change record before progressing.

Discovery or drafting alone is not completion. Do not mark an objective COMPLETED until its defined scope, integration, and audit gates are satisfied.

## Verification and continuity safeguards

- The anime is the primary continuity for the core database.
- Manga-only, film, OVA, special, anime-original, supplementary, and spin-off evidence remains explicitly labeled.
- Official publication/announcement is not automatically equivalent to implementation or canon confirmation.
- Atomic claims require source IDs and precise locators.
- Preserve contradictory claims and superseded history; do not silently overwrite.
- Do not infer manifestation age or equate first appearance, first observed use, first explanation, training, awakening, transfer, modification, and loss.
- Arc names and boundaries require attribution and may be editorial.
- Maintain INCOMPLETE as the overall status until the complete defined scope passes audit.

## Research batch and queue controls

The active research queue is maintained in [RESEARCH_QUEUE.md](RESEARCH_QUEUE.md). Progress snapshots and data counts remain in [RESEARCH_STATUS.md](RESEARCH_STATUS.md). Each batch must have a unique ID, scope, sources, status, completion criteria, integration destination, and audit outcome. Do not re-investigate completed work unless a source change, contradiction, correction, or explicit gap requires it.

## Automation

The project-local [source monitor](../data/research-monitor/README.md) is currently configured in GitHub Actions for every 15 minutes at :00, :15, :30 and :45 UTC, with manual dispatch defined in the workflow. This matches the current Universal Protocol and Bootstrap default. The project instruction supplied on 2026-12-03 requested a 30-minute cadence, which conflicts with the central 15-minute standard; no further cadence change will be made until that conflict is explicitly resolved.

- Checks the official anime website plus one rotating secondary source per run.
- Uses public pages and standard-library Python; no paid API is required.
- Stores content fingerprints and append-only change leads in the project repository.
- A changed fingerprint creates an UNREVIEWED lead only; it never edits canonical character, Quirk, episode, or claim records.
- A failed or blocked fetch must not replace the previous successful baseline.
- GitHub Actions detects page changes; it does not perform semantic research or verify canon.

Execution verification is recorded separately from schedule configuration in [INFRASTRUCTURE_REGISTER.md](INFRASTRUCTURE_REGISTER.md). Runs #2, #3, #4, #6, #8, #12, #13 and #14 have succeeded; #1, #5, #7, #9 and #11 failed; #10 was cancelled. All inspected runs were push-triggered. A scheduled-triggered run has not yet been observed.

## Infrastructure and security

See [INFRASTRUCTURE_REGISTER.md](INFRASTRUCTURE_REGISTER.md). Public repository files must not contain credentials, tokens, passwords, private personal information, private Dropbox share URLs, or confidential evidence. Dropbox remains read-only during this integration; no folder restructuring or evidence migration is performed without explicit authorization.

## Revision history

| Date | Change |
| --- | --- |
| 2026-12-03 | Adopted universal governance; documented canonical destinations, research lifecycle, continuity safeguards, automation boundaries, and infrastructure verification state. |

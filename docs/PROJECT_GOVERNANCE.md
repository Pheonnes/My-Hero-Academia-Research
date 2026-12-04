# Project Governance and Universal Standard Adoption

**Adoption status:** ACTIVE  
**Adopted:** 2026-12-03  
**Governing reference:** [Universal Research Governance Protocol](https://github.com/Pheonnes/universal-research-governance/blob/main/UNIVERSAL-RESEARCH-GOVERNANCE-PROTOCOL.md)  
**Bootstrap instructions:** [ChatGPT Project Bootstrap](https://github.com/Pheonnes/universal-research-governance/blob/main/CHATGPT-PROJECT-BOOTSTRAP.md)

## Authority and infrastructure

- **Canonical knowledge repository:** [Pheonnes/My-Hero-Academia-Research](https://github.com/Pheonnes/My-Hero-Academia-Research)
- **Evidence archive:** Dropbox folder `/My Hero Academia Research`; identity and contents are recorded in [INFRASTRUCTURE_REGISTER.md](INFRASTRUCTURE_REGISTER.md).
- **Research operations:** ChatGPT with connected GitHub and Dropbox capabilities. No background ChatGPT processing or automatic cross-chat synchronization is implied.
- **Notion:** retired as an active research or synchronization destination. No Notion migration is assumed complete without an available source inventory.

## Operating cycle

Research → verify → document → categorize → catalog → integrate → preserve evidence → audit → reconcile → archive → progress.

Every new research objective must first be checked against existing records, claims, source register, completed work and queue. A discovery remains a lead until it has been verified and integrated. Research volume is not a completion measure.

## Universal evidence classifications

Use the universal classifications for claim interpretation: CONFIRMED, OFFICIALLY ANNOUNCED, CORROBORATED, OBSERVED, UNVERIFIED, DISPUTED, OUTDATED and UNKNOWN.

Existing database verification states (UNVERIFIED, PARTIALLY_VERIFIED, VERIFIED, DISPUTED, REJECTED) remain in place as record-workflow states. Do not silently conflate a database workflow state with a universal evidence classification. Record confidence and the evidence locator separately.

## My Hero Academia-specific constraints retained

1. Anime-first core continuity. Manga, films, OVAs, shorts, specials, guidebooks, interviews and spin-offs remain explicitly scoped.
2. First appearance, first observed Quirk use, first named/explained use, first manifestation, training, technique development, awakening, transfer, modification, suppression, loss and restoration are distinct events.
3. Do not infer manifestation age or dates. Use UNKNOWN only when the relevant source has been checked and leaves the matter unstated; otherwise leave it unresearched.
4. Arc labels and boundaries are source-attributed and may be editorial.
5. Japanese official spellings remain primary until an official English localization is verified.
6. No historical claim or source is deleted to resolve a conflict. Supersede through an audit trail.
7. Overall project status remains INCOMPLETE until defined acceptance criteria are met.

## Research batch and completion controls

Each substantial batch records an ID, scope, objectives, source set, status, completion criteria, integrated destinations, audit result and unresolved matters. A batch is not complete merely because research or drafting is done. Update [RESEARCH_STATUS.md](RESEARCH_STATUS.md), [RESEARCH_QUEUE.md](RESEARCH_QUEUE.md), relevant catalogues and change history when progress materially changes.

## Automation policy

The project-local [30-minute source monitor](../data/research-monitor/README.md) is a change detector only. It checks the official anime website plus one rotating secondary source per run. A changed page creates an UNREVIEWED lead; it cannot edit canonical character, Quirk, episode or claim data. No paid API or TinyFish dependency is permitted without explicit authorization. Do not bypass site access restrictions. Keep secrets and private information out of this public repository.

## Platform consistency

GitHub is the permanent knowledge destination; Dropbox is the original/evidence archive. Do not duplicate the whole database in Dropbox. Every evidence file used in a claim must be identifiable by exact archive location or stable source URL. Mark evidence UNSYNCED when it has not been preserved or verified in Dropbox.

## Change history

- 2026-12-03 — Adopted Universal Research Governance; inspected existing repository, monitor, source configuration, monitor state, GitHub workflow history and Dropbox project root. No project data was replaced.

# Research Status and Next Work

**Last updated:** 2026-12-04  
**Overall status:** INCOMPLETE

## Workstream status

| Workstream | Status | Next handling |
|---|---|---|
| Anime episode archive | Official numbered episode archive reconciled across 1–170 | Continue detail-page ingestion in batches; archive coverage is not equivalent to full episode metadata |
| Character catalogue and Quirk development | Initial Class 1-A and main-character foundation entered | Expand faculty, professional heroes, villains, and lifecycle evidence without repeating completed profiles |
| Geography, locations, organizations, institutions, and worldbuilding | Foundation documentation exists; structured records still sparse | Populate only from official, locatable evidence |
| Specials, OVAs, films, anime-original material | Several separately listed categories identified; full cataloguing incomplete | Audit individual release pages and preserve format/continuity distinctions |

**Tool-cost decision:** TinyFish is discontinued for this project at the user's direction because it is not free. Do not poll the queued geography job or launch new TinyFish work.

## Structured data snapshot

| File | Records | Current state |
|---|---:|---|
| `data/sources.csv` | 140 | Official anime-site and independent metadata sources registered |
| `data/episode_archive_audit.csv` | 13 | Official archive coverage observations |
| `data/episodes.csv` | 101 | 100 numbered TV episode records (No.1–96, 112, 113, 121, 138) plus the post-finale special |
| `data/claims.csv` | 338 | Claim-level evidence rows |
| `data/characters.csv` | 21 | 20 Class 1-A students plus All Might; partially verified |
| `data/quirks.csv` | 19 | One For All plus 18 named Quirk records |
| `data/organizations.csv` | 1 | U.A. High School foundation record |
| `data/character_quirk_links.csv` | 20 | Character-to-Quirk links; Hagakure's link remains pending profile verification |
| `data/character_organization_links.csv` | 20 | Class 1-A student links to U.A. High School |
| `data/arcs.csv` | 0 | Header/schema only |
| `data/locations.csv` | 0 | Header/schema only |
| `data/events.csv` | 0 | Header/schema only |
| `data/episode_arc_links.csv` | 0 | Header/schema only |
| `data/character_appearances.csv` | 0 | Header/schema only |

## Episode archive findings

- Official season archives now establish continuous numbered TV episode coverage from No.1 through No.170: Season 1–4/legacy archive listings cover 1–88; Season 5 covers 89–113; Season 6 covers 114–138; Season 7 covers 139–159; Final Season covers 160–170.
- Legacy archive pages overlap some season-specific ranges; overlaps are retained as audit observations rather than counted as extra episodes.
- The official site separately lists `No.170+1 More` and the short `I am a hero too`. They are not folded into the 170-numbered episode sequence.
- One hundred numbered regular detail pages are represented as individual records: No.1–96, No.112, No.113, No.121, and No.138. The separately classified No.170+1 More special brings the episode table to 101 records. Their Japanese titles and Japan broadcast dates are source-backed; English title translations are recorded only as project renderings unless an official licensed English title is verified.
- Synopsis summaries for individually researched records are concise project translations/paraphrases of the official Japanese synopses, explicitly marked as such in the records.
- Episode detail coverage remains incomplete: 100 numbered detail records do not mean all 170 numbered episode pages have been researched. The next gaps begin at No.97–111, followed by later unrepresented ranges.

## Validation and quality boundaries

The archive audit is a page-level coverage register. Each individual episode row has a corresponding source record; claim-level evidence rows record native Japanese titles and Japan broadcast dates for the individually researched regular episodes. The wider catalogue remains INCOMPLETE.

## Next actions (non-redundant)

1. Continue individual episode ingestion by season, filling unrepresented episode numbers (next No.97–111) and recording original title, broadcast date, concise translated synopsis, and official page URL.
2. Audit all special, OVA, anime-original, recap, and film-related episode material independently from the numbered TV sequence.
3. Expand character coverage to U.A. faculty/staff and professional heroes using individual official profile pages.
4. Populate locations, organizations, and events from episode-level evidence, then create independently sourced relationship rows.
5. Establish arc boundaries with explicit attribution; do not present community arc labels as official.

## Known quality risks

- Archive index pages establish listing coverage, not detailed metadata for every episode.
- Japanese source titles remain primary unless an official English localization is verified.
- A project-translated synopsis is not an official English synopsis.
- Anime, manga, guidebook, film, OVA, spin-off, short, recap, and post-finale special continuity must not be conflated.
- Arc names and boundaries may be editorial.
- Quirk manifestation age, first appearance, first use, first explanation, awakening, transfer, and restoration are distinct data points.


## Universal governance adoption (2026-12-03)

- Adopted the [Universal Research Governance Protocol](https://github.com/Pheonnes/universal-research-governance/blob/main/UNIVERSAL-RESEARCH-GOVERNANCE-PROTOCOL.md) while preserving project-specific anime-first continuity and evidence rules.
- Canonical structured knowledge remains this GitHub repository; the existing Dropbox root `/My Hero Academia Research` is the supporting evidence archive. Its existing Paper foundation document was read at revision 4 and remains preserved as a supporting overview.
- Added [Research Governance](RESEARCH_GOVERNANCE.md), [Infrastructure Register](INFRASTRUCTURE_REGISTER.md), and [Research Queue](RESEARCH_QUEUE.md).
- Monitor configuration currently confirms cron `*/15 * * * *` and manual dispatch, matching the Universal Bootstrap default. The inspected run history (#1–14) contains push-triggered runs only: #2, #3, #4, #6, #8, #12, #13 and #14 succeeded; #1, #5, #7, #9 and #11 failed; #10 was cancelled. No scheduled-triggered run has been observed. The user's project instruction requested a 30-minute cadence, which conflicts with the current 15-minute Universal standard; the deployment remains at 15 minutes pending clarification.
- Dropbox was recursively inspected and the Paper foundation document read at revision 4; no Dropbox content was modified. No paid service or TinyFish was used.
- Structured data duplicate-ID reconciliation is documented in [CHANGE_HISTORY.md](CHANGE_HISTORY.md) and referenced by `data/record_revision_archive.jsonl`; the canonical CSVs now contain one active row per stable ID.


## Research batch MHA-EP-001 (2026-12-03)

- **Scope:** official Season 1 detail pages for regular episodes No.2–5.
- **Existing records checked:** episode, source, and claim registries; next available IDs confirmed as EP-S01-002–005, SRC-0045–0048, and CLAIM-0055–0066.
- **Findings integrated:** four episode rows, four official source rows, and twelve atomic claims (native Japanese title, Japan broadcast date, and project-translated synopsis summary per episode).
- **Source locators:** official episode pages for No.2–5, each with title/date at lines 39–41 and synopsis at line 47.
- **Verification:** Japanese titles and broadcast dates directly supported by official pages; synopsis summaries are explicitly labeled project translations/paraphrases, not official English text.
- **Continuity:** all four are regular ANIME-TV episodes; no arc assignment or character-appearance links inferred.
- **Audit:** CSV shape, stable IDs, and source/episode foreign keys checked before commit. Batch scope integrated; larger EP-001 objective remains IN PROGRESS.


## Research batch MHA-EP-002 (2026-12-03)

- **Scope:** official Season 1 detail pages for regular episodes No.6–7.
- **Existing records checked:** episode, source, and claim registries; next available IDs confirmed as EP-S01-006–007, SRC-0049–0050, and CLAIM-0067–0072.
- **Findings integrated:** two episode rows, two official source rows, and six atomic claims (native Japanese title, Japan broadcast date, and project-translated synopsis summary per episode).
- **Source locators:** official episode pages for No.6–7, each with title/date at lines 39–41 and synopsis at line 47.
- **Verification:** Japanese titles and broadcast dates directly supported by official pages; synopsis summaries are explicitly labeled project translations/paraphrases, not official English text.
- **Continuity:** both are regular ANIME-TV episodes; no arc assignment or character-appearance links inferred.
- **Audit:** IDs and source/episode foreign keys checked; each CSV update was fetched again after commit and verified. Larger EP-001 objective remains IN PROGRESS.


## Episode ingestion batch EP-001 — No.8

- **Scope:** Official Season 1 detail page for regular episode No.8.
- **Existing records checked:** `EP-S01-008`, `SRC-0051`, and `CLAIM-0073`–`CLAIM-0075` are already integrated.
- **Verification:** Official page confirms the native title `スタートライン、爆豪の。`, Japan broadcast date 2016-05-22, and the synopsis at line 47. The database synopsis is a project paraphrase, not official English text.
- **Continuity:** Regular ANIME-TV episode. No arc assignment or character-appearance links inferred.
- **Source:** https://heroaca.com/episodes/1st/ep08/

## Data integrity audit QA-DUP-2026-12-03-01

- Duplicate stable IDs were detected in source, episode, and claim tables during concurrent early-season ingestion.
- Duplicate rows were reconciled; alternative synopsis paraphrases for No.6 and No.7 were documented in [CHANGE_HISTORY.md](CHANGE_HISTORY.md), with the most complete source-aligned paraphrase retained.
- At the reconciliation checkpoint (before MHA-EP-004): 51 source rows, 14 episode rows, and 75 claim rows.
- Validation result: no duplicate source, episode, or claim IDs; all claim and episode source references resolve to registered source IDs.


## Research batch MHA-EP-003 (2026-12-03)

- **Scope:** audit the already-present official Season 1 episode No.8 record without duplicating its existing rows.
- **Existing records checked:** EP-S01-008, SRC-0051, and CLAIM-0073–0075 were already present in the canonical database.
- **Verification:** the official page confirms the native title `スタートライン、爆豪の。`, Japan broadcast date 2016-05-22, and the synopsis events summarized in the record. The summary remains a project translation/paraphrase, not official English copy.
- **Integration:** no duplicate episode/source/claim rows were added; existing IDs and references were retained.
- **Audit:** official page evidence independently checked; episode/source/claim relationship remains valid.


## Research batch MHA-EP-004 (2026-12-03)

- **Scope:** official Season 1 detail pages for regular episodes No.9–13.
- **Existing records checked:** episode, source, and claim registries; next IDs confirmed as EP-S01-009–013, SRC-0052–0058, and CLAIM-0076–0092.
- **Findings integrated:** five episode rows, seven source rows (five official detail pages plus two independent episode-10 date references), and seventeen atomic claims.
- **Source locators:** official pages No.9–13; title/date and synopsis locators recorded individually in data/sources.csv. Episode No.10's official page displays 2019-06-05 with a Sunday marker, which conflicts with the independently corroborated 2016-06-05 date from Google Play and TheTV.
- **Verification:** No.9, 11, 12, and 13 title/date/synopsis claims verified against official pages. No.10 title and synopsis verified against official page; its Japan broadcast date is set to 2016-06-05 based on two independent listings, while the official page's displayed 2019 value is retained as a separate source-anomaly claim.
- **Continuity:** all five are regular ANIME-TV episodes. No arc or character-appearance links inferred.
- **Audit:** source CSV field count corrected and validated; stable IDs and claim/episode source references checked after integration.


## Full structured-data integrity audit QA-CSV-2026-12-03-02

- **Scope:** all 13 structured CSV tables: characters, Quirks, organizations, episodes, arcs, locations, events, sources, claims, character–Quirk links, character–organization links, episode–arc links, and character appearances.
- **Result:** zero malformed CSV rows, zero duplicate stable IDs, and zero broken foreign-key references.
- **Cross-reference checks:** all claim subject IDs resolve to a registered entity; all claim source IDs resolve; all episode source IDs resolve; relationship endpoints and referenced source/entity/event/episode/arc/location IDs resolve wherever rows are populated.
- **Empty catalogues:** arcs, locations, events, episode–arc links, and character appearances remain schema-only. Their empty state is not counted as coverage completion.
- **Disposition:** QA-002 marked COMPLETED for the current integrity baseline. Re-run after future ingestion batches.

## Source-monitor audit update (2026-12-03)

- Monitor runs #4, #6, #8, #12, #13 and #14 succeeded; #5, #7, #9 and #11 failed during monitor-state integration; #10 was cancelled. The latest inspected success is run #14, push-triggered.
- The workflow now uses a concurrency group and checks out latest main with full history before running. Run #8 was queued after this change; its outcome remains pending verification.
- Six monitor change leads are present in `data/research-monitor/change-log.jsonl` and remain UNREVIEWED: official anime site `acdef41415764e409c70`; CBR `7d8a8d508704c44d65ee`, `c49a0964ae1f94443178`, `a3abde82cc156b7ef074`; ScreenRant `e725df3cbda961af43e2`, `3cf776893bd6fa313f12`. They are research leads only; no canon records changed from them.
- No scheduled-triggered run has yet been verified.

## Source-monitor verification update (2026-12-03)

- The workflow now serializes source-watch jobs and checks out latest main with full history. The script rotation bug (mismatched quarter_hour_slot/half_hour_slot variable) was corrected; the script now uses quarter_hour_slot with 900-second intervals. Runs #12, #13, and #14 succeeded after the correction, with 2/2 source checks on each inspected run.
- Runs #5 and #7 failed on stale-state rebases; runs #9 and #11 failed on the rotation-slot NameError; run #10 was cancelled while push events were queued. These failures and fixes remain documented in the infrastructure register.
- Six change events remain UNREVIEWED in the append-only monitor log: one official anime-site event, three CBR homepage events, and two Screen Rant homepage events. The official event excerpt contains MHA franchise-news headlines; generic homepage changes are low-priority noise. No canon records were changed from these leads.
- No scheduled-triggered run has yet been verified.



## Research batch MHA-EP-005 — interim checkpoint (2026-12-03)

- Initial integration covered No.14–15; the final batch was expanded to include No.16–17 after the next two official pages were audited.
- The complete No.14–17 scope, repaired source rows, and final record counts are documented in the later MHA-EP-005 section and docs/RESEARCH_BATCH_LOG.md.

## Research batch MHA-EP-005 (2026-12-03)

- **Scope:** Season 2 opening block, regular episodes No.14–17.
- **Existing records checked:** No.14–15 were already present as EP-S02-001–002 with sources SRC-0059–0060 and claims CLAIM-0093–0098; their official pages were re-opened and the malformed source CSV rows were repaired. No.16–17 were added as EP-S02-003–004 with sources SRC-0061–0062 and claims CLAIM-0099–0104.
- **Findings integrated:** four episode records in total, four official source records (two repaired, two added), and twelve claim records (six existing verified, six added).
- **Source locators:** official Season 2 pages No.14–17; titles/dates at lines 39–41 and synopses at line 47.
- **Verification:** Japanese titles and Japan broadcast dates are source-backed; English title localization is not asserted. Synopsis summaries are project translations/paraphrases.
- **Continuity:** all four are regular ANIME-TV episodes. No arc or character-appearance links inferred.
- **Audit:** source rows 59–60 repaired to the ten-column schema; full CSV and foreign-key validation follows integration.
- **Next:** regular episode No.18 onward.


## Post-MHA-EP-005 integrity audit QA-CSV-2026-12-03-04

- **Scope:** all 14 structured CSV datasets, including the 13 entity/relationship/source/claim tables and the episode archive audit table.
- **Result:** 23 episode records, 62 source records, 104 claims, and 13 archive audit observations. Zero malformed rows, zero duplicate stable IDs, and zero broken foreign-key references.
- **Cross-reference coverage:** all claims resolve to a known subject entity and source; all episode source IDs resolve; all populated relationship endpoints and archive-audit source IDs resolve.
- **Empty datasets:** arcs, locations, events, episode–arc links, and character appearances remain schema-only and are not represented as complete research coverage.
- **Disposition:** QA-002 remains COMPLETED for this post-batch baseline; rerun after subsequent ingestion.


## Research batch MHA-EP-006 (2026-12-03)

- **Scope:** official Season 2 detail pages for regular episodes No.18–19.
- **Existing records checked:** next IDs confirmed as EP-S02-005–006, SRC-0063–0064, and CLAIM-0105–0110.
- **Findings integrated:** two episode rows, two official source rows, and six atomic claims (native Japanese title, Japan broadcast date, and project-translated synopsis summary per episode).
- **Source locators:** official pages https://heroaca.com/episodes/2nd/ep18/ and https://heroaca.com/episodes/2nd/ep19/; title/date at lines 39–41 and synopsis at line 47.
- **Verification:** Japanese titles and dates verified against official pages; summaries are project translations/paraphrases, not official English copy.
- **Continuity:** both are regular ANIME-TV episodes, Season 2. No arc or character-appearance links inferred.
- **Audit:** all 14 structured CSV tables parsed; zero malformed rows, zero duplicate IDs, and zero broken foreign keys after integration.
- **Next:** regular episode No.20 onward.


## Research batch MHA-EP-007 (2026-12-03)

- **Scope:** official Season 2 detail pages for regular episodes No.20–23.
- **Existing records checked:** No.18–19 already exist as EP-S02-005–006 with SRC-0063–0064 and CLAIM-0105–0110 (MHA-EP-006). Next IDs confirmed as EP-S02-007–010, SRC-0065–0068, and CLAIM-0111–0122.
- **Findings integrated:** four episode rows, four official source rows, and twelve atomic claims (native Japanese title, Japan broadcast date, and project-translated synopsis summary per episode).
- **Source locators:** official pages https://heroaca.com/episodes/2nd/ep20/ through https://heroaca.com/episodes/2nd/ep23/; title/date at lines 39–41 and synopsis at line 47.
- **Verification:** Japanese titles and dates verified against official pages; summaries are project translations/paraphrases, not official English copy.
- **Continuity:** all four are regular ANIME-TV episodes, Season 2. No arc, awakening, or character-appearance links inferred.
- **Next:** regular episode No.24 onward.


## Post-MHA-EP-007 integrity audit QA-CSV-2026-12-03-05

- **Scope:** all 14 structured CSV datasets after No.20–23 integration.
- **Result:** 29 episode records, 68 source records, 122 claims, and 13 archive audit observations. Zero malformed rows, zero duplicate stable IDs, and zero broken foreign-key references.
- **Cross-reference coverage:** claim subjects and source IDs, episode source IDs, relationship endpoints, and archive-audit source references all resolve.
- **Empty catalogues:** arcs, locations, events, episode–arc links, and character appearances remain schema-only.
- **Disposition:** QA-002 remains COMPLETED for this post-batch baseline; rerun after subsequent ingestion.


## Research batch MHA-EP-008 (2026-12-03)

- **Scope:** official Season 2 detail pages for regular episodes No.24–27.
- **Existing records checked:** No.24–25 already existed as EP-S02-011–012, SRC-0069–0070, and CLAIM-0123–0128; their official pages were checked. No.26–27 were added as EP-S02-013–014, SRC-0071–0072, and CLAIM-0129–0134.
- **Findings integrated:** four episode rows, four official source rows, and twelve claim records (six existing verified, six added).
- **Source locators:** official pages https://heroaca.com/episodes/2nd/ep24/ through https://heroaca.com/episodes/2nd/ep27/; title/date at lines 39–41 and synopsis at line 47.
- **Verification:** Japanese titles and Japan broadcast dates are source-backed; English title localization is not asserted. Synopsis summaries are project translations/paraphrases.
- **Continuity:** all four are regular ANIME-TV episodes. No arc boundaries or character appearance links inferred.
- **Audit:** all 14 structured CSV tables parsed after integration; zero malformed rows, zero duplicate IDs, and zero broken foreign keys.
- **Next:** regular episode No.28 onward.


## Post-MHA-EP-008 integrity audit QA-CSV-2026-12-03-06

- **Scope:** all 14 structured CSV datasets after No.26–27 integration.
- **Result:** 33 episode records, 72 source records, 134 claims, and 13 archive audit observations. Zero malformed rows, zero duplicate stable IDs, and zero broken foreign-key references.
- **Cross-reference coverage:** claim subjects and source IDs, episode source IDs, relationship endpoints, and archive-audit source references all resolve.
- **Empty catalogues:** arcs, locations, events, episode–arc links, and character appearances remain schema-only.
- **Disposition:** QA-002 remains COMPLETED for this post-batch baseline; rerun after subsequent ingestion.


## Research batch MHA-EP-009 (2026-12-03)

- **Scope:** official Season 2 detail pages for regular episodes No.28–29.
- **Existing records checked:** next IDs confirmed as EP-S02-015–016, SRC-0073–0074, and CLAIM-0135–0140.
- **Findings integrated:** two episode rows, two official source rows, and six atomic claims (native Japanese title, Japan broadcast date, and project-translated synopsis summary per episode).
- **Source locators:** official pages https://heroaca.com/episodes/2nd/ep28/ and https://heroaca.com/episodes/2nd/ep29/; title/date and synopsis locators recorded in source register.
- **Verification:** Japanese titles and dates verified against official pages; summaries are project translations/paraphrases, not official English copy.
- **Continuity:** both are regular ANIME-TV episodes, Season 2. No arc or character-appearance links inferred.
- **Audit:** all 14 structured CSV tables parsed; zero malformed rows, zero duplicate IDs, and zero broken foreign keys after integration.
- **Next:** regular episode No.30 onward.


## Research batch MHA-EP-010 (2026-12-03)

- **Scope:** official Season 2 detail pages for regular episodes No.30–31.
- **Existing records checked:** next IDs confirmed as EP-S02-017–018, SRC-0075–0076, and CLAIM-0141–0146.
- **Findings integrated:** two episode rows, two official source rows, and six atomic claims (native Japanese title, Japan broadcast date, and project-translated synopsis summary per episode).
- **Source locators:** official pages https://heroaca.com/episodes/2nd/ep30/ and https://heroaca.com/episodes/2nd/ep31/; title/date and synopsis locators recorded in source register.
- **Verification:** Japanese titles and dates verified against official pages; summaries are project translations/paraphrases, not official English copy.
- **Continuity:** both are regular ANIME-TV episodes, Season 2. No arc or character-appearance links inferred.
- **Audit:** all 14 structured CSV tables parsed; zero malformed rows, zero duplicate IDs, and zero broken foreign keys after integration.
- **Next:** regular episode No.32 onward.


## Research batch MHA-EP-011 (2026-12-03)

- **Scope:** official Season 2 detail pages for regular episodes No.32–33.
- **Existing records checked:** next IDs confirmed as EP-S02-019–020, SRC-0077–0078, and CLAIM-0147–0152.
- **Findings integrated:** two episode rows, two official source rows, and six atomic claims (native Japanese title, Japan broadcast date, and project-translated synopsis summary per episode).
- **Source locators:** official pages https://heroaca.com/episodes/2nd/op32/ and https://heroaca.com/episodes/2nd/ep33/; title/date and synopsis locators recorded in source register.
- **Verification:** Japanese titles and dates verified against official pages; summaries are project translations/paraphrases, not official English copy.
- **Continuity:** both are regular ANIME-TV episodes, Season 2. No arc or character-appearance links inferred.
- **Audit:** all 14 structured CSV tables parsed; zero malformed rows, zero duplicate IDs, and zero broken foreign keys after integration.
- **Next:** regular episode No.34 onward.


## Research batch MHA-EP-012 (2026-12-03)

- **Scope:** official Season 2 detail pages for regular episodes No.34–35.
- **Existing records checked:** next IDs confirmed as EP-S02-021–022, SRC-0079–0080, and CLAIM-0153–0158.
- **Findings integrated:** two episode rows, two official source rows, and six atomic claims (native Japanese title, Japan broadcast date, and project-translated synopsis summary per episode).
- **Source locators:** official pages https://heroaca.com/episodes/2nd/ep34/ and https://heroaca.com/episodes/2nd/ep35/; title/date and synopsis locators recorded in source register.
- **Verification:** Japanese titles and dates verified against official pages; summaries are project translations/paraphrases, not official English copy.
- **Continuity:** both are regular ANIME-TV episodes, Season 2. No arc or character-appearance links inferred.
- **Audit:** all 14 structured CSV tables parsed; zero malformed rows, zero duplicate IDs, and zero broken foreign keys after integration.
- **Next:** regular episode No.36 onward.


## Research batch MHA-EP-013 (2026-12-03)

- **Scope:** official Season 2 detail pages for regular episodes No.36–37.
- **Existing records checked:** next IDs confirmed as EP-S02-023–024, SRC-0081–0082, and CLAIM-0159–0164.
- **Findings integrated:** two episode rows, two official source rows, and six atomic claims (native Japanese title, Japan broadcast date, and project-translated synopsis summary per episode).
- **Source locators:** official pages https://heroaca.com/episodes/2nd/ep36/ and https://heroaca.com/episodes/2nd/ep37/; title/date and synopsis locators recorded in source register.
- **Verification:** Japanese titles and dates verified against official pages; summaries are project translations/paraphrases, not official English copy.
- **Continuity:** both are regular ANIME-TV episodes, Season 2. No arc or character-appearance links inferred.
- **Audit:** all 14 structured CSV tables parsed; zero malformed rows, zero duplicate IDs, and zero broken foreign keys after integration.
- **Next:** regular episode No.38 onward.


## Research batch MHA-EP-014 (2026-12-03)

- **Scope:** official Season 2 finale No.38 and Season 3 premiere No.39.
- **Existing records checked:** next IDs confirmed as EP-S02-025 and EP-S03-001, SRC-0083–0084, and CLAIM-0165–0170.
- **Findings integrated:** two episode rows, two official source rows, and six atomic claims (native Japanese title, Japan broadcast date, and project-translated synopsis summary per episode).
- **Source locators:** official pages https://heroaca.com/episodes/2nd/ep38/ and https://heroaca.com/episodes/3rd/ep39/; title/date and synopsis locators recorded in source register.
- **Verification:** Japanese titles and dates verified against official pages; summaries are project translations/paraphrases, not official English copy.
- **Continuity:** No.38 is Season 2 episode 25; No.39 is Season 3 episode 1. This preserves the season boundary rather than treating overall episode numbers as season numbers.
- **Audit:** all 14 structured CSV tables parsed; zero malformed rows, zero duplicate IDs, and zero broken foreign keys after integration.
- **Next:** regular episode No.40 onward.


## Research batch MHA-EP-015 (2026-12-03)

- **Scope:** official Season 3 detail pages for regular episodes No.40–41.
- **Existing records checked:** next IDs confirmed as EP-S03-002–003, SRC-0085–0086, and CLAIM-0171–0176.
- **Findings integrated:** two episode rows, two official source rows, and six atomic claims (native Japanese title, Japan broadcast date, and project-translated synopsis summary per episode).
- **Source locators:** official pages https://heroaca.com/episodes/3rd/ep40/ and https://heroaca.com/episodes/3rd/ep41/; title/date and synopsis locators recorded in source register.
- **Verification:** Japanese titles and dates verified against official pages; summaries are project translations/paraphrases, not official English copy.
- **Continuity:** both are regular ANIME-TV episodes, Season 3 episodes 2–3. Season-specific numbering is preserved.
- **Audit:** all 14 structured CSV tables parsed; zero malformed rows, zero duplicate IDs, and zero broken foreign keys after integration.
- **Next:** regular episode No.42 onward.


## 2026-12-04 — Episode No.95 ingestion and scheduled-monitor verification

- Added official Season 5 episode 7 detail-page source `SRC-0140` for No.95 (Japanese title `第３試合`, Japan broadcast date 2021-05-08).
- Added episode record `EP-S05-007` and atomic evidence claims `CLAIM-0336` through `CLAIM-0338` for title, broadcast date, and a clearly labeled project English translation/paraphrase of the official Japanese synopsis.
- Confirmed GitHub Actions scheduled workflow run #36 completed successfully; the 15-minute schedule is executing. Monitor change leads remain unreviewed and are not canon by default.
- Next episode-detail gap: No.97 onward; No.96 is already represented.

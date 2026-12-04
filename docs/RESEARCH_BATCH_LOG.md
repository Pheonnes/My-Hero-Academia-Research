# Research Batch Log

This log records scoped research batches after integration and audit. It supplements, but does not replace, the active [Research Queue](RESEARCH_QUEUE.md) or live [Research Status](RESEARCH_STATUS.md).

## MHA-EP-001 — Season 1 episode detail pages No.2–5

- **Date:** 2026-12-03
- **Objective:** EP-001 — regular episode detail metadata, Season 1 opening batch.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages for TV episodes No.2, No.3, No.4, and No.5.
- **Excluded:** arc boundaries, appearance mapping, English localized titles, exact scene timestamps, and non-numbered specials.
- **Existing foundation checked:** `episodes.csv`, `sources.csv`, `claims.csv`, `data/README.md`, `CATALOG_INDEX.md`, and research queue. IDs were allocated sequentially without reuse.
- **Sources:** `SRC-0045`–`SRC-0048`; official page URLs are recorded in `data/sources.csv`.
- **Integrated records:** `EP-S01-002`–`EP-S01-005`; 4 episode rows, 4 source rows, and 12 claim rows (`CLAIM-0055`–`CLAIM-0066`).
- **Evidence:** Japanese source-native title and Japan broadcast date on each official page; official Japanese synopsis translated/paraphrased into concise project summaries.
- **Verification:** title/date claims VERIFIED with HIGH confidence. Synopsis summary claims VERIFIED with HIGH confidence as source-grounded project translations; they are not represented as official English copy.
- **Audit:** 17-column episode CSV, 10-column source CSV, and 11-column claims CSV shape checked; IDs unique; new episode source IDs resolve; new claim subject and source IDs resolve.
- **Limitations:** no English title localization asserted; no arcs or character appearance links inferred from synopses.
- **Next:** continue Season 1 episodes No.6–13; then proceed to Season 2 in numeric order.


## MHA-EP-002 — Season 1 episode detail pages No.6–7

- **Date:** 2026-12-03
- **Objective:** EP-001 — regular episode detail metadata, Season 1 continuation.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages for TV episodes No.6 and No.7.
- **Sources:** SRC-0049–SRC-0050; official URLs and exact locators are recorded in data/sources.csv.
- **Integrated records:** EP-S01-006–EP-S01-007; 2 episode rows, 2 source rows, and 6 claim rows (CLAIM-0067–CLAIM-0072).
- **Evidence:** Japanese source-native titles, Japan broadcast dates, and official Japanese synopses summarized in project English.
- **Verification:** title/date and source-grounded synopsis summaries marked VERIFIED; English title localization not asserted.
- **Reconciliation:** duplicate second-ingestion variants for these IDs were reconciled under QA-DUP-2026-12-03-01. Alternative synopsis paraphrases are documented in docs/CHANGE_HISTORY.md; one canonical row per stable ID remains.
- **Next:** Season 1 episodes No.8–13 (No.8 subsequently completed in MHA-EP-003).


## MHA-EP-004 — Season 1 episode detail pages No.9–13

- **Date:** 2026-12-03
- **Objective:** EP-001 — regular episode detail metadata, Season 1 completion batch.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages for TV episodes No.9–13.
- **Sources:** SRC-0052–SRC-0058; five official episode pages plus Google Play and TheTV references for the No.10 date discrepancy.
- **Integrated records:** EP-S01-009–EP-S01-013; 5 episode rows, 7 source rows, and 17 claim rows (CLAIM-0076–CLAIM-0092).
- **Evidence:** Japanese source-native titles, Japan broadcast dates, and official Japanese synopses summarized in project English.
- **Date anomaly:** the official No.10 page displays 2019-06-05 with a Sunday marker; Google Play and TheTV independently list 2016-06-05. The episode row uses 2016-06-05, and the erroneous official-page display is preserved separately in CLAIM-0082 and docs/CHANGE_HISTORY.md.
- **Verification:** No.9, 11, 12, 13 claims verified against official pages. No.10 title/synopsis verified against official page; broadcast date corroborated by two independent references.
- **Audit:** source CSV repaired to ten columns per row; duplicate IDs and claim/source references checked after commit.
- **Next:** regular episode No.14 onward, beginning Season 2.


## MHA-EP-005 — Season 2 opening episodes No.14–17

- **Date:** 2026-12-03
- **Objective:** EP-001 — regular episode detail metadata, Season 2 opening block.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages for TV episodes No.14–17.
- **Existing records checked:** EP-S02-001–002, SRC-0059–0060, and CLAIM-0093–0098 already existed for No.14–15; official pages were re-opened and source rows corrected to the required ten-column CSV schema. No.16–17 were then added as EP-S02-003–004, SRC-0061–0062, and CLAIM-0099–0104.
- **Sources:** four official Season 2 episode pages, URLs and locators in data/sources.csv.
- **Integrated records:** 4 episode records, 4 source records, and 12 claim records; two episode/source/claim sets were verified and repaired, two added.
- **Evidence:** Japanese source-native titles, Japan broadcast dates, and official Japanese synopses summarized in project English.
- **Verification:** title/date claims VERIFIED with HIGH confidence; synopsis summaries are explicitly project translations/paraphrases, not official English copy.
- **Limitations:** no English localized titles, arc boundaries, or character appearance links inferred.
- **Audit:** source rows 59–60 repaired to ten columns; all 14 structured CSV datasets validated after integration. Zero malformed rows, duplicate IDs, or broken foreign-key references.
- **Next:** regular episode No.18 onward.

## MHA-EP-006 — Season 2 episode detail pages No.18–19

- **Date:** 2026-12-03
- **Objective:** EP-001 — regular episode detail metadata, Season 2 continuation.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages for TV episodes No.18–19.
- **Sources:** SRC-0063–SRC-0064; official Season 2 episode pages, URLs and locators in data/sources.csv.
- **Integrated records:** EP-S02-005–EP-S02-006; 2 episode rows, 2 source rows, and 6 atomic claims (CLAIM-0105–CLAIM-0110).
- **Evidence:** Japanese source-native titles, Japan broadcast dates, and official Japanese synopses summarized in project English.
- **Verification:** title/date claims VERIFIED with HIGH confidence; synopsis summaries are explicitly project translations/paraphrases, not official English copy.
- **Limitations:** no English localized titles, arc boundaries, or character appearance links inferred.
- **Audit:** all 14 structured CSV datasets validated after integration. Zero malformed rows, duplicate IDs, or broken foreign-key references.
- **Next:** regular episode No.20 onward.


## MHA-EP-007 — Season 2 episode detail pages No.20–23

- **Date:** 2026-12-03
- **Objective:** EP-001 — regular episode detail metadata, Season 2 continuation.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages for TV episodes No.20–23.
- **Existing records checked:** No.18–19 are already integrated as EP-S02-005–006 with SRC-0063–0064 and CLAIM-0105–0110 (MHA-EP-006). IDs for this batch were then allocated sequentially as EP-S02-007–010, SRC-0065–0068, and CLAIM-0111–0122.
- **Sources:** SRC-0065–SRC-0068; official URLs and exact locators are recorded in data/sources.csv.
- **Integrated records:** 4 episode rows, 4 source rows, and 12 claim rows.
- **Evidence:** Japanese source-native titles, Japan broadcast dates, and official Japanese synopses summarized in project English.
- **Verification:** title/date and source-grounded synopsis summaries marked VERIFIED; English title localization not asserted.
- **Limitations:** no arc boundaries, Quirk awakening events, or character appearance links inferred from synopses.
- **Audit:** all 14 structured CSV datasets validated after integration; zero malformed rows, duplicate IDs, or broken foreign-key references.
- **Next:** regular episode No.24 onward.


## MHA-EP-008 — Season 2 episode detail pages No.24–27

- **Date:** 2026-12-03
- **Objective:** EP-001 — regular episode detail metadata, Season 2 continuation.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages for TV episodes No.24–27.
- **Existing records checked:** No.24–25 already existed as EP-S02-011–012, SRC-0069–0070, and CLAIM-0123–0128; official pages were checked. No.26–27 were added as EP-S02-013–014, SRC-0071–0072, and CLAIM-0129–0134.
- **Sources:** SRC-0069–SRC-0072; official URLs and exact locators are recorded in data/sources.csv.
- **Integrated records:** 4 episode rows, 4 source rows, and 12 claim rows; two existing records verified, two added.
- **Evidence:** Japanese source-native titles, Japan broadcast dates, and official Japanese synopses summarized in project English.
- **Verification:** title/date and source-grounded synopsis summaries marked VERIFIED; English title localization not asserted.
- **Limitations:** no arc boundaries, Quirk awakening events, or character appearance links inferred from synopses.
- **Audit:** all 14 structured CSV datasets validated after integration; zero malformed rows, duplicate IDs, or broken foreign-key references.
- **Next:** regular episode No.28 onward.

## MHA-EP-009 — Season 2 episode detail pages No.28–29

- **Date:** 2026-12-03
- **Objective:** EP-001 — regular episode detail metadata, Season 2 continuation.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages for TV episodes No.28–29.
- **Sources:** SRC-0073–SRC-0074; official page URLs and exact locators are recorded in data/sources.csv.
- **Integrated records:** EP-S02-015–EP-S02-016; 2 episode rows, 2 source rows, and 6 atomic claims (CLAIM-0135–CLAIM-0140).
- **Evidence:** Japanese source-native titles, Japan broadcast dates, and official Japanese synopses summarized in project English.
- **Verification:** title/date claims VERIFIED with HIGH confidence; synopsis summaries are explicitly project translations/paraphrases, not official English copy.
- **Limitations:** no English localized titles, arc boundaries, or character appearance links inferred.
- **Audit:** all 14 structured CSV datasets validated after integration. Zero malformed rows, duplicate IDs, or broken foreign-key references.
- **Next:** regular episode No.30 onward.

## MHA-EP-010 — Season 2 episode detail pages No.30–31

- **Date:** 2026-12-03
- **Objective:** EP-001 — regular episode detail metadata, Season 2 continuation.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages for TV episodes No.30–31.
- **Sources:** SRC-0075–SRC-0076; official page URLs and exact locators are recorded in data/sources.csv.
- **Integrated records:** EP-S02-017–EP-S02-018; 2 episode rows, 2 source rows, and 6 atomic claims (CLAIM-0141–CLAIM-0146).
- **Evidence:** Japanese source-native titles, Japan broadcast dates, and official Japanese synopses summarized in project English.
- **Verification:** title/date claims VERIFIED with HIGH confidence; synopsis summaries are explicitly project translations/paraphrases, not official English copy.
- **Limitations:** no English localized titles, arc boundaries, or character appearance links inferred.
- **Audit:** all 14 structured CSV datasets validated after integration. Zero malformed rows, duplicate IDs, or broken foreign-key references.
- **Next:** regular episode No.32 onward.

## MHA-EP-011 — Season 2 episode detail pages No.32–33

- **Date:** 2026-12-03
- **Objective:** EP-001 — regular episode detail metadata, Season 2 continuation.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages for TV episodes No.32–33.
- **Sources:** SRC-0077–SRC-0078; official page URLs and exact locators are recorded in data/sources.csv.
- **Integrated records:** EP-S02-019–EP-S02-020; 2 episode rows, 2 source rows, and 6 atomic claims (CLAIM-0147–CLAIM-0152).
- **Evidence:** Japanese source-native titles, Japan broadcast dates, and official Japanese synopses summarized in project English.
- **Verification:** title/date claims VERIFIED with HIGH confidence; synopsis summaries are explicitly project translations/paraphrases, not official English copy.
- **Limitations:** no English localized titles, arc boundaries, or character appearance links inferred.
- **Audit:** all 14 structured CSV datasets validated after integration. Zero malformed rows, duplicate IDs, or broken foreign-key references.
- **Next:** regular episode No.34 onward.

## MHA-EP-012 — Season 2 episode detail pages No.34–35

- **Date:** 2026-12-03
- **Objective:** EP-001 — regular episode detail metadata, Season 2 continuation.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages for TV episodes No.34–35.
- **Sources:** SRC-0079–SRC-0080; official page URLs and exact locators are recorded in data/sources.csv.
- **Integrated records:** EP-S02-021–EP-S02-022; 2 episode rows, 2 source rows, and 6 atomic claims (CLAIM-0153–CLAIM-0158).
- **Evidence:** Japanese source-native titles, Japan broadcast dates, and official Japanese synopses summarized in project English.
- **Verification:** title/date claims VERIFIED with HIGH confidence; synopsis summaries are explicitly project translations/paraphrases, not official English copy.
- **Limitations:** no English localized titles, arc boundaries, or character appearance links inferred.
- **Audit:** all 14 structured CSV datasets validated after integration. Zero malformed rows, duplicate IDs, or broken foreign-key references.
- **Next:** regular episode No.36 onward.

## MHA-EP-013 — Season 2 episode detail pages No.36–37

- **Date:** 2026-12-03
- **Objective:** EP-001 — regular episode detail metadata, Season 2 continuation.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages for TV episodes No.36–37.
- **Sources:** SRC-0081–SRC-0082; official page URLs and exact locators are recorded in data/sources.csv.
- **Integrated records:** EP-S02-023–EP-S02-024; 2 episode rows, 2 source rows, and 6 atomic claims (CLAIM-0159–CLAIM-0164).
- **Evidence:** Japanese source-native titles, Japan broadcast dates, and official Japanese synopses summarized in project English.
- **Verification:** title/date claims VERIFIED with HIGH confidence; synopsis summaries are explicitly project translations/paraphrases, not official English copy.
- **Limitations:** no English localized titles, arc boundaries, or character appearance links inferred.
- **Audit:** all 14 structured CSV datasets validated after integration. Zero malformed rows, duplicate IDs, or broken foreign-key references.
- **Next:** regular episode No.38 onward.

## MHA-EP-014 — Season 2 finale No.38 and Season 3 premiere No.39

- **Date:** 2026-12-03
- **Objective:** EP-001 — regular episode detail metadata, Season 2 completion and Season 3 start.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages for TV episodes No.38–39.
- **Sources:** SRC-0083–SRC-0084; official page URLs and exact locators are recorded in data/sources.csv.
- **Integrated records:** EP-S02-025 and EP-S03-001; 2 episode rows, 2 source rows, and 6 atomic claims (CLAIM-0165–CLAIM-0170).
- **Evidence:** Japanese source-native titles, Japan broadcast dates, and official Japanese synopses summarized in project English.
- **Verification:** title/date claims VERIFIED with HIGH confidence; synopsis summaries are explicitly project translations/paraphrases, not official English copy.
- **Continuity:** No.38 is the final regular TV episode of Season 2; No.39 is Season 3 episode 1. Season-specific numbering is preserved.
- **Audit:** all 14 structured CSV datasets validated after integration. Zero malformed rows, duplicate IDs, or broken foreign-key references.
- **Next:** regular episode No.40 onward.

## MHA-EP-015 — Season 3 episode detail pages No.40–41

- **Date:** 2026-12-03
- **Objective:** EP-001 — regular episode detail metadata, Season 3 continuation.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages for TV episodes No.40–41.
- **Sources:** SRC-0085–SRC-0086; official page URLs and exact locators are recorded in data/sources.csv.
- **Integrated records:** EP-S03-002–EP-S03-003; 2 episode rows, 2 source rows, and 6 atomic claims (CLAIM-0171–CLAIM-0176).
- **Evidence:** Japanese source-native titles, Japan broadcast dates, and official Japanese synopses summarized in project English.
- **Verification:** title/date claims VERIFIED with HIGH confidence; synopsis summaries are explicitly project translations/paraphrases, not official English copy.
- **Limitations:** no English localized titles, arc boundaries, or character appearance links inferred.
- **Audit:** all 14 structured CSV datasets validated after integration. Zero malformed rows, duplicate IDs, or broken foreign-key references.
- **Next:** regular episode No.42 onward.

## MHA-EP-016 — Season 3 episode detail pages No.42–47

- **Date:** 2026-12-04
- **Objective:** EP-001 — regular episode detail metadata, Season 3 continuation.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official episode detail pages No.42–47.
- **Existing foundation checked:** episode, source and claim tables; the archive index already listed the range, but no individual records existed.
- **Sources:** SRC-0087–SRC-0092; six official anime episode detail pages.
- **Integrated records:** EP-S03-004–EP-S03-009; 6 episode rows, 6 source rows and 18 atomic claims (CLAIM-0177–CLAIM-0194).
- **Evidence:** source-native Japanese titles, Japan broadcast dates, and official Japanese synopses summarized in project English.
- **Verification:** title/date/synopsis claims are linked to official detail pages; synopsis text is explicitly a project translation/paraphrase, not official English copy.
- **Limitations:** no English localized titles, arc boundaries, or character appearance links inferred. No claims added from secondary sources.
- **Next:** regular episode No.48 onward.

## MHA-EP-017 — Season 3 episode detail pages No.48–53

- **Date:** 2026-12-04
- **Objective:** EP-001 — regular episode detail metadata, Season 3 continuation.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official episode detail pages No.48–53.
- **Existing foundation checked:** episode, source and claim tables; No.42–47 were the latest integrated regular episodes.
- **Sources:** SRC-0093–SRC-0098; six official anime episode detail pages. Japanese heading, Japan broadcast date and synopsis were checked at the page-level locators recorded in sources.csv.
- **Integrated records:** EP-S03-010–EP-S03-015; 6 episode rows, 6 source rows and 18 atomic claims (CLAIM-0195–CLAIM-0212).
- **Evidence:** source-native Japanese titles, Japan broadcast dates, and official Japanese synopses summarized in project English.
- **Verification:** title/date/synopsis claims are linked to official detail pages; synopsis text is explicitly a project translation/paraphrase, not official English copy.
- **Limitations:** no English localized titles, arc boundaries, or character appearance links inferred. No secondary-source claims added.
- **Audit:** CSV structure, unique IDs and claim foreign-key references validated after integration.
- **Next:** regular episode No.54 onward.

## MHA-EP-018 — Season 3 episode detail pages No.54–59

- **Date:** 2026-12-04
- **Objective:** EP-001 — regular numbered episode detail metadata, Season 3 continuation.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official episode detail pages No.54–59.
- **Existing foundation checked:** episode, source and claim tables; No.48–53 were the latest integrated numbered episodes.
- **Sources:** SRC-0099–SRC-0104; six official anime episode detail pages. Japanese heading, Japan broadcast date and synopsis were checked at the page-level locators recorded in sources.csv.
- **Integrated records:** EP-S03-016–EP-S03-021; 6 episode rows, 6 source rows and 18 atomic claims (CLAIM-0213–CLAIM-0230).
- **Special handling:** official No.58 is explicitly identified as a movie-linked special; it remains in the official overall numbering, with episode_format SPECIAL_TV rather than being silently treated as an ordinary episode.
- **Verification:** source-native Japanese titles and broadcast dates are transcribed; synopsis text is explicitly a project translation/paraphrase, not official English copy.
- **Limitations:** no English localized titles, arc boundaries, or character appearance links inferred. No secondary-source claims added.
- **Audit:** CSV structure, unique IDs and claim foreign-key references validated after integration.
- **Next:** regular numbered episode No.60 onward.

## MHA-EP-019 — Season 3 finale and Season 4 opening episodes No.60–65

- **Date:** 2026-12-04
- **Objective:** EP-001 — official numbered episode metadata, Season 3 completion and Season 4 opening.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages No.60–65. No.60–63 complete Season 3; No.64–65 begin Season 4.
- **Existing foundation checked:** episodes.csv, sources.csv, claims.csv, and the active research queue. Existing records ended at No.59 in the contiguous range; allocated next unique episode/source/claim IDs.
- **Sources:** SRC-0105–SRC-0110; six official anime episode detail pages.
- **Integrated records:** EP-S03-022–EP-S03-025 and EP-S04-001–EP-S04-002; 6 episode rows, 6 source rows and 18 atomic claims (CLAIM-0231–CLAIM-0248).
- **Evidence:** Japanese source titles and Japan broadcast dates transcribed from official pages; every synopsis translated/paraphrased into English.
- **English policy:** English project translations are recorded in each episode note. Japanese source titles remain in original_title for source fidelity; English translations are clearly distinguished from official licensed localizations.
- **Continuity:** No.63 is Season 3 episode 25; No.64 is Season 4 episode 1. The season transition is explicit rather than inferred from overall numbering alone.
- **Verification:** official title/date/synopsis source locators recorded in sources.csv; all three claims per episode marked VERIFIED/HIGH against the official detail page.
- **Limitations:** no arc boundaries, character appearance junctions, or Quirk event records inferred from synopsis alone.
- **Audit:** run duplicate-ID, CSV-width, and claim foreign-key validation after integration; update totals below.
- **Next:** regular numbered episode No.66 onward (Season 4 episode 3).

## MHA-EP-020 — Season 4 episode detail pages No.66–71

- **Date:** 2026-12-03
- **Objective:** EP-001 — official numbered episode metadata, Season 4 continuation.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages No.66–71 (Season 4 episodes 3–8).
- **Existing foundation checked:** episode, source and claim tables; No.60–65 were the latest integrated records. Allocated the next unique episode, source and claim IDs.
- **Sources:** SRC-0111–SRC-0116; six official anime episode detail pages.
- **Integrated records:** EP-S04-003–EP-S04-008; 6 episode rows, 6 source rows and 18 atomic claims (CLAIM-0249–CLAIM-0266).
- **Evidence:** source-native Japanese titles and Japan broadcast dates transcribed from official pages; all synopsis summaries translated/paraphrased into English.
- **English policy:** project English translations are documented in episode notes; Japanese titles remain in original_title. No project translation is represented as a licensed official localization.
- **Verification:** official detail-page locators are recorded in sources.csv; title/date/synopsis claims are linked to their corresponding official pages.
- **Limitations:** no arc boundaries, character appearance junctions, or Quirk event records inferred beyond the synopsis evidence.
- **Audit:** post-commit validation passed for the three core tables: episodes.csv (77 records), sources.csv (116 records), claims.csv (266 records). All CSV row widths match their schemas; no duplicate IDs; all claim-to-source and claim-to-episode references resolve. Full 14-table validation remains pending.
- **Next:** regular numbered episode No.72 onward (Season 4 episode 9).
 
## MHA-EP-021 — Season 4 episode detail pages No.72–77

- **Date:** 2026-12-03
- **Objective:** EP-001 — official numbered episode metadata, Season 4 continuation.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages No.72–77 (Season 4 episodes 9–14).
- **Existing foundation checked:** episode, source and claim tables; No.66–71 were the latest integrated records. Allocated the next unique episode, source and claim IDs.
- **Sources:** SRC-0117–SRC-0122; six official anime episode detail pages.
- **Integrated records:** EP-S04-009–EP-S04-014; 6 episode rows, 6 source rows and 18 atomic claims (CLAIM-0267–CLAIM-0284).
- **Evidence:** source-native Japanese titles and Japan broadcast dates transcribed from official pages; synopsis summaries translated/paraphrased into English.
- **English policy:** project English title translations are documented in episode notes; Japanese titles remain in original_title. No project translation is represented as a licensed official localization.
- **Verification:** official detail-page locators recorded in sources.csv; title/date/synopsis claims linked to corresponding official pages.
- **Limitations:** no arc boundaries, character appearance junctions, or Quirk event records inferred beyond synopsis evidence.
- **Audit:** post-commit core-table validation passed: episodes.csv (83 records), sources.csv (122 records), claims.csv (284 records). All CSV row widths match their schemas; no duplicate IDs; all claim-to-source and claim-to-episode references resolve. Full 14-table validation remains pending.
- **Next:** regular numbered episode No.78 onward (Season 4 episode 15).
 
## MHA-EP-022 — Season 4 episode detail pages No.78–83

- **Date:** 2026-12-03
- **Objective:** EP-001 — official numbered episode metadata, Season 4 continuation.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages No.78–83 (Season 4 episodes 15–20).
- **Existing foundation checked:** episode, source and claim tables; No.72–77 were the latest integrated records. Allocated the next unique episode, source and claim IDs.
- **Sources:** SRC-0123–SRC-0128; six official anime episode detail pages.
- **Integrated records:** EP-S04-015–EP-S04-020; 6 episode rows, 6 source rows and 18 atomic claims (CLAIM-0285–CLAIM-0302).
- **Evidence:** source-native Japanese titles and Japan broadcast dates transcribed from official pages; synopsis summaries translated/paraphrased into English.
- **English policy:** project English title translations are documented in episode notes; Japanese titles remain in original_title. No project translation is represented as a licensed official localization.
- **Verification:** official detail-page locators recorded in sources.csv; title/date/synopsis claims linked to corresponding official pages.
- **Limitations:** no arc boundaries, character appearance junctions, or Quirk event records inferred beyond synopsis evidence.
- **Audit:** post-commit core-table validation passed: episodes.csv (89 records), sources.csv (128 records), claims.csv (302 records). All CSV row widths match their schemas; no duplicate IDs; all claim-to-source and claim-to-episode references resolve. Full 14-table validation remains pending.
- **Next:** regular numbered episode No.84 onward (Season 4 episode 21).
 
## MHA-EP-023 — Season 4 finale block, episode detail pages No.84–88

- **Date:** 2026-12-03
- **Objective:** EP-001 — official numbered episode metadata, Season 4 completion.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages No.84–88 (Season 4 episodes 21–25).
- **Existing foundation checked:** episode, source and claim tables; No.78–83 were the latest integrated records. Allocated the next unique episode, source and claim IDs.
- **Sources:** SRC-0129–SRC-0133; five official anime episode detail pages.
- **Integrated records:** EP-S04-021–EP-S04-025; 5 episode rows, 5 source rows and 15 atomic claims (CLAIM-0303–CLAIM-0317).
- **Evidence:** source-native Japanese titles and Japan broadcast dates transcribed from official pages; synopsis summaries translated/paraphrased into English.
- **English policy:** project English title translations are documented in episode notes; Japanese titles remain in original_title. No project translation is represented as a licensed official localization.
- **Season transition:** No.88 is Season 4 episode 25; the next numbered episode, No.89, begins Season 5.
- **Special handling:** No.88’s official synopsis is brief; the English summary is intentionally limited to what the official source states.
- **Audit:** post-commit core-table validation passed: episodes.csv (94 records), sources.csv (133 records), claims.csv (317 records). All CSV row widths match their schemas; no duplicate IDs; all claim-to-source and claim-to-episode references resolve. Full 14-table validation remains pending.
- **Next:** regular numbered episode No.89 onward (Season 5 episode 1).

## QA-002 — Full structured-data integrity audit

- **Date:** 2026-12-03
- **Objective:** Validate all 14 structured CSV datasets for schema consistency, duplicate primary IDs and configured foreign-key integrity.
- **Status:** COMPLETED (technical validation only; dataset coverage remains incomplete).
- **Tables checked:** arcs.csv, character_appearances.csv, character_organization_links.csv, character_quirk_links.csv, characters.csv, claims.csv, episode_arc_links.csv, episode_archive_audit.csv, episodes.csv, events.csv, locations.csv, organizations.csv, quirks.csv and sources.csv.
- **Counts:** 94 episode records; 133 source records; 317 claims; 21 characters; 19 Quirks; 20 character-organization links; 20 character-Quirk links; 13 episode archive audit rows; 1 organization.
- **Result:** all row widths match their table headers; no duplicate primary IDs; no missing configured foreign keys; all claim subjects resolve to known records; all claim source references resolve.
- **Coverage gaps:** arcs.csv, character_appearances.csv, episode_arc_links.csv, events.csv and locations.csv contain zero data rows. The current organization, character, Quirk and relationship catalogues are also partial. Structural integrity does not imply canon coverage completeness.
- **Next:** continue episode ingestion at No.89 (Season 5 episode 1), then prioritize arc, location, event and organization population with source-backed records.
 
## MHA-EP-024 — Season 5 opening episode detail pages No.89–94

- **Date:** 2026-12-03
- **Objective:** EP-001 — official numbered episode metadata, Season 5 opening.
- **Status:** COMPLETED (batch scope only; parent EP-001 remains IN PROGRESS).
- **Scope:** official detail pages No.89–94 (Season 5 episodes 1–6).
- **Existing foundation checked:** episode, source and claim tables; No.88 was the latest contiguous record, while No.96 and later selected records already existed. No.95 remains a known gap and was not silently skipped.
- **Sources:** SRC-0134–SRC-0139; six official anime episode detail pages.
- **Integrated records:** EP-S05-001–EP-S05-006; 6 episode rows, 6 source rows and 18 atomic claims (CLAIM-0318–CLAIM-0335).
- **Evidence:** source-native Japanese titles and Japan broadcast dates transcribed from official pages; synopsis summaries translated/paraphrased into English.
- **English policy:** project English title translations are documented in episode notes; Japanese titles remain in original_title. No project translation is represented as a licensed official localization.
- **Verification:** official detail-page locators recorded in sources.csv; title/date/synopsis claims linked to corresponding official pages.
- **Limitations:** no arc boundaries, character appearance junctions, or Quirk event records inferred beyond synopsis evidence.
- **Audit:** post-commit core-table validation passed: episodes.csv (100 records), sources.csv (139 records), claims.csv (335 records). All CSV row widths match their schemas; no duplicate IDs; all claim-to-source and claim-to-episode references resolve. Full 14-table integrity audit completed separately under QA-002 on 2026-12-03.
- **Next:** fill No.95 (Season 5 episode 7), then continue No.97 onward because No.96 is already present.

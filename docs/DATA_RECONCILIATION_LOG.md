# Data Reconciliation Log

**Last updated:** 2026-12-03  
**Purpose:** Preserve the history of structured-record reconciliation without retaining duplicate active IDs.

## 2026-12-03 — Duplicate episode/source/claim IDs

A quality check found duplicate physical rows for the following stable IDs:

- Episodes: `EP-S01-006`, `EP-S01-007`.
- Sources: `SRC-0049`, `SRC-0050`.
- Claims: `CLAIM-0067` through `CLAIM-0072`.

All copies referred to the same official Season 1 episode detail pages. The two source rows for each source ID were identical and have one canonical active row retained.

### Episode synopsis variants preserved

**EP-S01-006 / CLAIM-0069**

- Superseded synopsis wording: “After Izuku demonstrates control during the Quirk-apprehension test, All Might begins indoor combat training; Izuku and Uraraka face Iida and Bakugo, who immediately attacks.”
- Retained active wording: “Following the Quirk-apprehension test, All Might assigns an indoor battle-training exercise in hero-villain pairs; Izuku and Uraraka face Iida and Bakugo, who is angry that Izuku has a Quirk.”

**EP-S01-007 / CLAIM-0072**

- Superseded synopsis wording: “During indoor combat training, Bakugo attacks Izuku; Izuku relies on accumulated hero knowledge and strategy with Uraraka as their team attempts to win the exercise.”
- Retained active wording: “The indoor battle training continues: Bakugo attacks Izuku directly, while Izuku uses accumulated hero knowledge and strategy with Uraraka; Bakugo launches a powerful attack from his costume.”

The alternative phrasings are preserved here for historical traceability. The retained wording is still a project translation/paraphrase of the official Japanese synopsis, not official English copy.

### Resolution

- Retain one active row per stable ID in each canonical CSV.
- For episode synopsis rows, retain the more specific version and preserve the alternative wording above.
- For exact duplicate title/date claims, retain one active row; no distinct fact is lost.
- Do not allocate new IDs for alternate wording of the same claim.
- No underlying source or historical investigation was discarded.

**Verification gate:** Re-fetch the three CSV files after reconciliation; confirm unique IDs and valid source/episode references.
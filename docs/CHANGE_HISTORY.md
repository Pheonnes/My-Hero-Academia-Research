# Change History and Data Integrity Audit

## 2026-12-03 — Duplicate identifiers in early episode ingestion

**Audit ID:** QA-DUP-2026-12-03-01  
**Scope:** `data/sources.csv`, `data/episodes.csv`, `data/claims.csv`  
**Reason:** Concurrent episode-ingestion updates created repeated rows under the same stable identifiers. This is a data-integrity issue, not additional canon evidence.

### Findings

- `SRC-0049` and `SRC-0050` each appeared twice with identical source metadata.
- `EP-S01-006` and `EP-S01-007` each appeared twice. Their episode identity, Japanese title, broadcast date, format and source link matched; synopsis paraphrases differed.
- `CLAIM-0067`, `CLAIM-0068`, `CLAIM-0070`, and `CLAIM-0071` each appeared twice with identical claim values.
- `CLAIM-0069` and `CLAIM-0072` each appeared twice with different project-translated synopsis paraphrases for the same official source locator.

### Reconciliation

- Retain one source row for each of `SRC-0049` and `SRC-0050`; exact duplicate rows are redundant and are preserved in repository version history.
- Retain one episode row for each of `EP-S01-006` and `EP-S01-007`. Use the more specific paraphrase that tracks the official Japanese synopsis:
  - No.6: the Quirk-apprehension test, next-day indoor battle training, hero/villain pairs, Izuku and Ochaco versus Iida and Bakugo, and Bakugo's immediate attack.
  - No.7: the battle between the two pairs, Bakugo's direct attack, Izuku's knowledge and quick thinking, the joint strategy with Ochaco, and Bakugo's costume-hidden attack.
- Retain one instance of each identical title/date claim.
- For synopsis claims `CLAIM-0069` and `CLAIM-0072`, retain the more complete paraphrase that best reflects the official source passage. The superseded paraphrases are recorded below and remain recoverable from Git history.

### Superseded paraphrase variants

| Claim ID | Superseded project paraphrase | Retained basis |
|---|---|---|
| CLAIM-0069 | “All Might begins indoor combat training; Izuku and Uraraka face Iida and Bakugo, who immediately attacks.” | More complete summary records the test context, next-day training, team roles, Bakugo's anger, and opening attack. |
| CLAIM-0072 | “During indoor combat training, Bakugo attacks Izuku; Izuku and Uraraka use strategy to try to win the exercise.” | More complete summary records both teams, Bakugo's rage, Izuku's knowledge and quick thinking, Ochaco's joint strategy, and the costume-hidden attack. |

### Primary verification

- No.6 official detail page: https://heroaca.com/episodes/1st/ep06/ — Japanese title and date at lines 39–41; synopsis at line 47.
- No.7 official detail page: https://heroaca.com/episodes/1st/ep07/ — Japanese title and date at lines 39–41; synopsis at line 47.

### Integrity result

After deduplication, verify unique IDs across all three files and confirm that every claim source ID resolves to `data/sources.csv`, and every episode source ID resolves to a registered source. Preserve the larger episode-ingestion objective as IN PROGRESS; this cleanup does not complete it.


## 2026-12-03 — Episode No.10 official broadcast-date anomaly

**Audit ID:** QA-EP10-DATE-2026-12-03-01  
**Scope:** EP-S01-010 / No.10, official page SRC-0053, independent references SRC-0057 and SRC-0058.

### Finding

The official anime page for No.10 (https://heroaca.com/episodes/1st/ep10/) displays the broadcast date as 2019-06-05 while also labeling the weekday as Sunday. This is inconsistent with the series' Season 1 chronology and with two independent listings.

### Independent cross-checks

- Google Play's My Hero Academia TV catalogue lists No.10 as 6/5/16 (https://play.google.com/store/tv/show?id=ELnm67-5jYRDitE9aXwWgw; episode 10 listing around lines 143–148).
- WEBザテレビジョン lists No.10 as 2016年6月5日 TBS (https://thetv.jp/program/0000896875/10/; lines 64–70 and 236–237).

### Data treatment

- EP-S01-010.air_date_japan is set to 2016-06-05, supported by the two independent listings.
- CLAIM-0082 preserves the official page's displayed 2019-06-05 value as a source-display fact, not as the canonical broadcast date.
- The episode notes and source reliability notes flag the official metadata anomaly. No silent correction or source overwrite was made.


## 2026-12-03 — Full structured CSV integrity audit

**Audit ID:** QA-CSV-2026-12-03-02  
**Scope:** all 13 structured CSV datasets.

### Result

- Zero malformed CSV rows.
- Zero duplicate stable IDs across entity, relationship, source, episode, and claim tables.
- Zero broken foreign-key references in populated tables.
- All claim subjects and source references resolve; all episode source references resolve; populated relationship endpoints resolve to existing entity records.
- Empty arc, location, event, episode–arc, and appearance tables remain schema-only and are not represented as researched coverage.

**Disposition:** QA-002 completed for this baseline. Repeat the audit after each future ingestion batch.


## 2026-12-03 — Season 2 source-row schema repair

**Audit ID:** QA-CSV-SRC-2026-12-03-03  
**Scope:** SRC-0059 and SRC-0060, official Season 2 episode pages No.14–15.

The two source rows had malformed quoting around the locator field, causing the rows to parse as twelve columns instead of the required ten. The values were reconstructed from their recorded source metadata and exact URLs, then rewritten with valid CSV quoting. No factual claim values or source locators were changed. Both records now parse as ten columns.


## 2026-12-03 — Post-MHA-EP-005 full data integrity audit

**Audit ID:** QA-CSV-2026-12-03-04  
**Scope:** all 14 structured CSV datasets after the Season 2 No.14–17 ingestion.

- Verified 23 episode records, 62 sources, 104 claims, and 13 episode archive audit observations.
- Zero malformed CSV rows, duplicate stable IDs, or broken foreign-key references.
- Claim subjects, claim sources, episode sources, relationship endpoints, and archive-audit source references all resolve.
- Empty arc, location, event, episode–arc, and appearance tables remain schema-only.

**Disposition:** QA-002 remains COMPLETED for this baseline. Re-run after the next ingestion batch.

## 2026-12-03 — Post-MHA-EP-006 full data integrity audit

**Audit ID:** QA-CSV-2026-12-03-05  
**Scope:** all 14 structured CSV datasets after the Season 2 No.18–19 ingestion.

- Verified 25 episode records, 64 sources, 110 claims, and 13 episode archive audit observations.
- Zero malformed CSV rows, duplicate stable IDs, or broken foreign-key references.
- Claim subjects, claim sources, episode sources, relationship endpoints, and archive-audit source references all resolve.
- Empty arc, location, event, episode–arc, and appearance tables remain schema-only.

**Disposition:** QA-002 remains COMPLETED for this baseline. Re-run after the next ingestion batch.


## 2026-12-03 — Post-MHA-EP-007 full data integrity audit

**Audit ID:** QA-CSV-2026-12-03-05  
**Scope:** all 14 structured CSV datasets after the Season 2 No.20–23 ingestion.

- Verified 29 episode records, 68 sources, 122 claims, and 13 episode archive audit observations.
- Zero malformed CSV rows, duplicate stable IDs, or broken foreign-key references.
- Claim subjects, claim sources, episode sources, relationship endpoints, and archive-audit source references all resolve.
- Empty arc, location, event, episode–arc, and appearance tables remain schema-only.

**Disposition:** QA-002 remains COMPLETED for this baseline. Re-run after the next ingestion batch.


## 2026-12-03 — Post-MHA-EP-008 full data integrity audit

**Audit ID:** QA-CSV-2026-12-03-06  
**Scope:** all 14 structured CSV datasets after the Season 2 No.24–27 ingestion.

- Verified 33 episode records, 72 sources, 134 claims, and 13 episode archive audit observations.
- Zero malformed CSV rows, duplicate stable IDs, or broken foreign-key references.
- Claim subjects, claim sources, episode sources, relationship endpoints, and archive-audit source references all resolve.
- Empty arc, location, event, episode–arc, and appearance tables remain schema-only.

**Disposition:** QA-002 remains COMPLETED for this baseline. Re-run after the next ingestion batch.

## 2026-12-03 — Post-MHA-EP-009 full data integrity audit

**Audit ID:** QA-CSV-2026-12-03-06  
**Scope:** all 14 structured CSV datasets after the Season 2 No.28–29 ingestion.

- Verified 35 episode records, 74 sources, 140 claims, and 13 episode archive audit observations.
- Zero malformed CSV rows, duplicate stable IDs, or broken foreign-key references.
- Claim subjects, claim sources, episode sources, relationship endpoints, and archive-audit source references all resolve.
- Empty arc, location, event, episode–arc, and appearance tables remain schema-only.

**Disposition:** QA-002 remains COMPLETED for this baseline. Re-run after the next ingestion batch.

## 2026-12-03 — Post-MHA-EP-010 full data integrity audit

**Audit ID:** QA-CSV-2026-12-03-07  
**Scope:** all 14 structured CSV datasets after the Season 2 No.30–31 ingestion.

- Verified 37 episode records, 76 sources, 146 claims, and 13 episode archive audit observations.
- Zero malformed CSV rows, duplicate stable IDs, or broken foreign-key references.
- Claim subjects, claim sources, episode sources, relationship endpoints, and archive-audit source references all resolve.
- Empty arc, location, event, episode–arc, and appearance tables remain schema-only.

**Disposition:** QA-002 remains COMPLETED for this baseline. Re-run after the next ingestion batch.

## 2026-12-03 — Post-MHA-EP-011 full data integrity audit

**Audit ID:** QA-CSV-2026-12-03-08  
**Scope:** all 14 structured CSV datasets after the Season 2 No.32–33 ingestion.

- Verified 39 episode records, 78 sources, 152 claims, and 13 episode archive audit observations.
- Zero malformed CSV rows, duplicate stable IDs, or broken foreign-key references.
- Claim subjects, claim sources, episode sources, relationship endpoints, and archive-audit source references all resolve.
- Empty arc, location, event, episode–arc, and appearance tables remain schema-only.

**Disposition:** QA-002 remains COMPLETED for this baseline. Re-run after the next ingestion batch.

## 2026-12-03 — Post-MHA-EP-012 full data integrity audit

**Audit ID:** QA-CSV-2026-12-03-09  
**Scope:** all 14 structured CSV datasets after the Season 2 No.34–35 ingestion.

- Verified 41 episode records, 80 sources, 158 claims, and 13 episode archive audit observations.
- Zero malformed CSV rows, duplicate stable IDs, or broken foreign-key references.
- Claim subjects, claim sources, episode sources, relationship endpoints, and archive-audit source references all resolve.
- Empty arc, location, event, episode–arc, and appearance tables remain schema-only.

**Disposition:** QA-002 remains COMPLETED for this baseline. Re-run after the next ingestion batch.

## 2026-12-03 — Post-MHA-EP-013 full data integrity audit

**Audit ID:** QA-CSV-2026-12-03-10  
**Scope:** all 14 structured CSV datasets after the Season 2 No.36–37 ingestion.

- Verified 43 episode records, 82 sources, 164 claims, and 13 episode archive audit observations.
- Zero malformed CSV rows, duplicate stable IDs, or broken foreign-key references.
- Claim subjects, claim sources, episode sources, relationship endpoints, and archive-audit source references all resolve.
- Empty arc, location, event, episode–arc, and appearance tables remain schema-only.

**Disposition:** QA-002 remains COMPLETED for this baseline. Re-run after the next ingestion batch.

## 2026-12-03 — Post-MHA-EP-014 full data integrity audit

**Audit ID:** QA-CSV-2026-12-03-11  
**Scope:** all 14 structured CSV datasets after the Season 2 finale and Season 3 premiere ingestion.

- Verified 45 episode records, 84 sources, 170 claims, and 13 episode archive audit observations.
- Zero malformed CSV rows, duplicate stable IDs, or broken foreign-key references.
- Claim subjects, claim sources, episode sources, relationship endpoints, and archive-audit source references all resolve.
- Empty arc, location, event, episode–arc, and appearance tables remain schema-only.

**Disposition:** QA-002 remains COMPLETED for this baseline. Re-run after the next ingestion batch.

## 2026-12-03 — Post-MHA-EP-015 full data integrity audit

**Audit ID:** QA-CSV-2026-12-03-12  
**Scope:** all 14 structured CSV datasets after the Season 3 No.40–41 ingestion.

- Verified 47 episode records, 86 sources, 176 claims, and 13 episode archive audit observations.
- Zero malformed CSV rows, duplicate stable IDs, or broken foreign-key references.
- Claim subjects, claim sources, episode sources, relationship endpoints, and archive-audit source references all resolve.
- Empty arc, location, event, episode–arc, and appearance tables remain schema-only.

**Disposition:** QA-002 remains COMPLETED for this baseline. Re-run after the next ingestion batch.


## 2026-12-04 — Episode No.95 and scheduled-monitor confirmation

- Added `SRC-0140`, the official Season 5 episode 7 detail page, and `EP-S05-007` for overall episode No.95 (2021-05-08; Japanese title `第３試合`).
- Added `CLAIM-0336`–`CLAIM-0338` for the original title, Japan broadcast date, and project-translated synopsis summary. The English synopsis is explicitly not represented as official English copy.
- Verified scheduled GitHub Actions run #36 completed successfully, resolving the prior uncertainty about whether the 15-minute cron actually fires.

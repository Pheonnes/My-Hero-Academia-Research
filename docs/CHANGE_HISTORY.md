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

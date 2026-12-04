# Project Infrastructure Register

**Last verified:** 2026-12-03 (local project date; recursive Dropbox inventory completed)
**Status:** CONFIGURED; monitoring baseline established; full evidence archive reconciliation pending.

## Canonical platforms

| Platform | Identifier / location | Purpose | Verification |
|---|---|---|---|
| GitHub | [Pheonnes/My-Hero-Academia-Research](https://github.com/Pheonnes/My-Hero-Academia-Research), default branch `main` | Sole canonical home for finalized documentation, structured data, research queue, source register and revision history | Repository and files inspected on 2026-12-03 |
| Dropbox | Folder `/My Hero Academia Research` | Original files and supporting evidence archive | Folder metadata and full recursive inventory inspected on 2026-12-03 |
| ChatGPT | Current project workspace with connected GitHub and Dropbox integrations | Research, source evaluation, evidence extraction, documentation and authorized repository operations | Available in this session; not a background synchronization service |

## Dropbox root inventory

The verified Dropbox root currently contains one item:

- `My Hero Academia Research — Project Foundation & Research Architecture.paper` (existing supporting Paper document; revision 4 read successfully).

A complete recursive listing of this project root returned exactly one item: the foundation Paper document. No separate evidence exports, screenshots, source snapshots, or nested folders were present under this root at the time of inspection. The listing completed with no further pages. The Paper document was read successfully at revision 4. No Dropbox changes were made during this audit.

## Source-monitor deployment

| Item | Current state |
|---|---|
| Workflow | [research-source-watch.yml](../.github/workflows/research-source-watch.yml) |
| Workflow ID | `440390693`; state ACTIVE |
| Schedule | `:17` and `:47` UTC each hour (30-minute cadence; explicit project-specific override to the Bootstrap's 15-minute default) |
| Manual dispatch | Declared in workflow YAML; dispatch action not exposed through current connected tools |
| Monitor script | [research_monitor.py](../scripts/research_monitor.py), Python standard library |
| Source config | [sources.json](../data/research-monitor/sources.json) |
| State | [state.json](../data/research-monitor/state.json) |
| Change log | `change-log.jsonl` is append-only and is created when changes are detected; not present at this audit |
| Checks per run | Official anime website + one rotating secondary source |
| Baselines | Official anime website and CBR present in current state |
| Latest inspected successful run | [Run #3](https://github.com/Pheonnes/My-Hero-Academia-Research/actions/runs/47253874060), push-triggered, success; log reports 2/2 checks succeeded and 0 content changes |
| Prior successful run | [Run #2](https://github.com/Pheonnes/My-Hero-Academia-Research/actions/runs/47253818751), push-triggered, success |
| Initial failed run | [Run #1](https://github.com/Pheonnes/My-Hero-Academia-Research/actions/runs/47253713435); a non-fast-forward push failure was corrected by adding rebase-before-push in the workflow |
| Access restriction | A configured Fandom episode-index source returned HTTP 403 and was excluded from rotation; no access restriction was bypassed |
| Scheduled-run verification | Not yet observed in available run history; the three inspected runs were push-triggered |
| Semantic review | Manual research step; monitor events remain UNREVIEWED and are never canonical facts |

The monitor uses no paid API. The workflow has repository contents write permission only to commit monitor state and change evidence.

## Reconciliation status

- GitHub canonical foundation: VERIFIED.
- Dropbox project root identity: VERIFIED.
- Dropbox root recursive inventory: VERIFIED; contains only the foundation Paper document (revision 4).
- GitHub-to-Dropbox evidence-file cross-references: NOT YET ESTABLISHED for individual claim evidence.
- 30-minute schedule configuration: VERIFIED in workflow YAML; retained per the explicit project instruction despite the 15-minute Bootstrap default.
- Successful workflow execution: VERIFIED for two push-triggered runs.
- Successful scheduled execution: PENDING.
- Monitor source baselines: PARTIALLY ESTABLISHED (2 sources currently in state; source config contains additional rotating sources).
- Full source/evidence archive: INCOMPLETE.

## Audit log

| Date | Change / observation |
|---|---|
| 2026-12-03 | Inspected GitHub root, documentation, structured data, workflow, monitor script, source configuration and state; inspected Dropbox root metadata and recursively listed all descendants (one Paper document, revision 4); inspected workflow runs #1–#3 and run #3 logs. |

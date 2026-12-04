# Project Infrastructure Register

**Last verified:** 2026-12-04 (monitor deployment, run history, source configuration, baselines and change log rechecked; Dropbox inventory remains the 2026-12-03 verified snapshot)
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
| Schedule | `:00`, `:15`, `:30` and `:45` UTC each hour (15-minute cadence) |
| Manual dispatch | Declared in workflow YAML; dispatch action not exposed through current connected tools |
| Monitor script | [research_monitor.py](../scripts/research_monitor.py), Python standard library |
| Source config | [sources.json](../data/research-monitor/sources.json) |
| State | [state.json](../data/research-monitor/state.json) |
| Change log | [change-log.jsonl](../data/research-monitor/change-log.jsonl); append-only; 6 UNREVIEWED events currently recorded |
| Checks per run | Official anime website + one rotating secondary source |
| Concurrency protection | Group mha-research-source-watch; cancel-in-progress false; workflow checks out latest main with full history before monitoring | Configured; latest-main checkout committed after stale-event-SHA rebase conflicts in runs #5 and #7 |
| Source coverage | 20 configured sources (1 primary + 19 secondary); 3 baselines established (official anime site, CBR, Screen Rant); 17 configured sources have not yet been baselined |
| Latest inspected successful run | [Run #14](https://github.com/Pheonnes/My-Hero-Academia-Research/actions/runs/47256621853), push-triggered, success; log reports 2/2 checks succeeded and 1 content change detected |
| Other successful runs | Runs #2, #3, #4, #6, #8, #12, #13, and #14 were push-triggered successes; all eight are push events, not scheduled executions |
| Failed runs | #1 initial non-fast-forward failure; #5, #7 and #9 failed during monitor-state rebases; #11 failed during source rotation because a slot variable was undefined. The script was corrected to use `quarter_hour_slot` with 900-second slots; runs #12–#14 succeeded. |
| Access restriction | A configured Fandom episode-index source returned HTTP 403 and was excluded from rotation; no access restriction was bypassed |
| Latest run after latest-main checkout change | [Run #14](https://github.com/Pheonnes/My-Hero-Academia-Research/actions/runs/47256621853), success; latest-main checkout and monitor commit passed |
| Run-history audit | 14 total runs (#1–#14); 8 success, 5 failure, 1 cancelled; all 14 were `push` events |\n| Scheduled-run verification | Not yet observed; latest API run-list inspection still shows zero `schedule` events |
| Semantic review | Manual research step; monitor events remain UNREVIEWED and are never canonical facts |

The monitor uses no paid API. The workflow has repository contents write permission only to commit monitor state and change evidence.

## Reconciliation status

- GitHub canonical foundation: VERIFIED.
- Dropbox project root identity: VERIFIED.
- Dropbox root recursive inventory: VERIFIED; contains only the foundation Paper document (revision 4).
- GitHub-to-Dropbox evidence-file cross-references: NOT YET ESTABLISHED for individual claim evidence.
- 15-minute schedule configuration: VERIFIED in workflow YAML. The user's project instruction requested 30 minutes, which conflicts with the Universal Bootstrap default; the current deployment remains at 15 minutes pending clarification.
- Successful workflow execution: VERIFIED for eight push-triggered runs (#2, #3, #4, #6, #8, #12, #13, #14); five failures and one cancellation are recorded.
- Successful scheduled execution: PENDING.
- Monitor source baselines: PARTIALLY ESTABLISHED (3 sources currently in state; source config contains additional rotating sources).
- Full source/evidence archive: INCOMPLETE.

## Audit log

| Date | Change / observation |
|---|---|
| 2026-12-03 | Inspected GitHub root, documentation, structured data, workflow, monitor script, source configuration and state; inspected Dropbox root metadata and recursively listed all descendants (one Paper document, revision 4); inspected workflow runs #1–#3 and run #3 logs. |

## Monitor concurrency and change-lead audit (2026-12-03)

- Workflow runs #4 and #6 succeeded on push events; each reported 2/2 source checks succeeded. Run #4 recorded one content change; run #6 recorded one content change.
- Runs #5 and #7 failed during rebase because their monitor-state commits were based on stale event snapshots. The concurrency group is configured, but serialization alone did not resolve stale event-SHA checkouts.
- Workflow update 74c31493 added checkout of the latest main branch (ref: main, fetch-depth: 0) before running the monitor. Run #8 succeeded after this change; subsequent successful runs #12–#14 also passed.
- The append-only change log now contains six UNREVIEWED events: official anime site acdef41415764e409c70; CBR 7d8a8d508704c44d65ee, c49a0964ae1f94443178, a3abde82cc156b7ef074; Screen Rant e725df3cbda961af43e2 and 3cf776893bd6fa313f12. The official-site excerpt contains franchise-news headlines; the CBR and Screen Rant homepage changes are generic site content. None has been promoted into canon data.
- Scheduled-triggered execution remains unverified.

## Monitor run verification update (2026-12-03)

- Runs #8, #12, #13, and #14 completed successfully after latest-main checkout and 15-minute quarter-hour rotation fixes. Run #14 is the latest inspected success; its job completed all steps and reports 2/2 source checks with one content change.
- Runs #9 and #11 failed at the source-check step because the rotation-slot variable was undefined. The script now consistently declares and uses `quarter_hour_slot` with 900-second intervals; successful runs #12–#14 verify the correction.
- Run #10 was cancelled while overlapping push events were queued under the concurrency group. Runs #5 and #7 were earlier rebase conflicts; latest-main checkout is now in place.
- Six append-only UNREVIEWED change events are present: official anime site acdef41415764e409c70; CBR 7d8a8d508704c44d65ee and c49a0964ae1f94443178; Screen Rant e725df3cbda961af43e2 and 3cf776893bd6fa313f12; CBR a3abde82cc156b7ef074. The CBR/Screen Rant events are generic homepage changes; the official event contains MHA franchise news headlines. None has been promoted to canon.
- No scheduled-triggered run has yet been observed.


## Monitor verification update (2026-12-04)

- Re-fetched the workflow definition and GitHub workflow metadata. Workflow ID 440390693 remains ACTIVE; cron is `*/15 * * * *`; manual `workflow_dispatch` is declared; the workflow targets `main` and uses a serialized concurrency group.
- Re-fetched the complete Actions run collection: 14 runs total. All 14 are push-triggered; eight succeeded (#2, #3, #4, #6, #8, #12, #13, #14), five failed (#1, #5, #7, #9, #11), and one was cancelled (#10). No scheduled-triggered run is yet present.
- Inspected the latest successful run #14 job steps and logs: checkout, Python setup, source check and commit/push all succeeded; 2/2 source checks succeeded and one content change was recorded.
- Inspected failure logs for #9 and #11: both exposed the undefined `half_hour_slot` variable. The current script now declares and uses `quarter_hour_slot` with 900-second intervals; runs #12–#14 passed after that correction.
- Source configuration contains 20 sources (one primary official anime site and 19 rotating secondary sources). State contains three baselines: official anime site, CBR and Screen Rant. The remaining 17 sources still require first-fetch baselines as the rotation advances.
- The append-only change log contains six UNREVIEWED events: one official anime-site homepage change and five CBR/Screen Rant homepage changes. The latter are generic homepage noise; the official event includes franchise-news headlines. No event has been promoted into canon data.
- The configured workflow is active and the latest push-triggered execution is successful. Scheduled execution remains UNVERIFIED until a run with event `schedule` is observed. GitHub's scheduled event can be delayed; a push-triggered success does not prove the cron fired.

# My Hero Academia source monitor

This project checks its configured research sources every 15 minutes through GitHub Actions.

## Schedule
- Runs at :00, :15, :30 and :45 UTC every hour.
- Each run checks the official anime website plus one rotating secondary source.
- Secondary sources rotate by 15-minute time slot.
- A manual run is available through the Actions tab.

## Evidence handling
- First successful fetch establishes a baseline; it is not a claim that the source has no recent updates.
- A visible-text fingerprint change creates an `UNREVIEWED` event in `change-log.jsonl`.
- Changes are leads for investigation, not verified canon facts.
- The monitor never edits character, Quirk, episode, or claim records automatically.
- Source tier and priority are discovery/monitoring metadata, not proof of authority.
- Failed or blocked fetches are reported in the workflow log and do not replace the previous baseline.

## Files
- `sources.json` — source URLs and monitoring policy.
- `state.json` — last successful content fingerprints and HTTP validators.
- `change-log.jsonl` — append-only unreviewed change events.

## Limits
The monitor checks HTML-visible text only, may detect layout or dynamic-content noise, and does not crawl linked pages or interpret meaning. Every detected change must be reviewed against the project's source-use and continuity rules before updating the database.

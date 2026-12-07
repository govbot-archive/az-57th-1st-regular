# Arizona legislature: 57th Legislature - First Regular Session (57th-1st-regular)

**A finished legislative session, archived.** 2025-01-13 to 2025-04-26 (OpenStates' dates).
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, scraped once after the session ended (2026-12-05), when Govbot moved to one
repo per session (Nov 2026). It was `govbot-data/az-57th-1st-regular` until it moved here; its git history is that
scrape and the text extraction after it. Nothing here is scraped again. Corrections are made as visible
commits until the repo is locked read-only.

| | |
|---|---|
| This session's data, with its full git history | this repo |
| The raw scrape it was built from | [govbot-archive/az-57th-1st-regular-scraper](https://github.com/govbot-archive/az-57th-1st-regular-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Where this data came from | [PROVENANCE.md](PROVENANCE.md) |

## Known gaps
- 17 roll-call votes are missing: Govbot's formatter dropped each as a copy of another vote with the same bill, day, motion, chamber and counts, though each has its own page on azleg.gov (e.g. SB 1739: three "failed to pass" Senate votes, 6-23, on 2025-06-19, of which only the first is here).
- 2 votes in OpenStates' bulk export are not here; both are empty (0-0).

## Layout
`country:us/state:az/sessions/57th-1st-regular/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is when Govbot first scraped it (2026-12-05 for every action here: the session was scraped once, after it ended).
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.
- `files/`: bill text (PDFs and web pages) and its extracted text, for the bills that have them

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".

# Provenance: Arizona 57th Legislature - First Regular Session

This repo is the archive of one finished legislative session: **Arizona 57th Legislature - First Regular Session**
(OpenStates session id `57th-1st-regular`, 2025-01-13 to 2025-04-26). It holds only that session's folder:

    country:us/state:az/sessions/57th-1st-regular/

| | |
|---|---|
| Bills | 1,854 |
| Bills with roll-call votes | 890 |
| Roll-call votes | 3,139 |
| Bills with extracted text | 1,854 |
| Checked against | OpenStates' bulk export (generated 2025-12-23): 1,854 bills, every one here; 3,158 roll-call votes, of which this repo has all but 19 (see Known gaps) |
| Scraped | run [47563068542](https://github.com/govbot-archive/az-57th-1st-regular-scraper/actions/runs/47563068542), 2026-12-05, on a GitHub-hosted runner through Govbot's proxy: OpenStates' `az` scraper, `bills` |
| Raw scrape | [`govbot-archive/az-57th-1st-regular-scraper`](https://github.com/govbot-archive/az-57th-1st-regular-scraper) @ [`01aad0ac`](https://github.com/govbot-archive/az-57th-1st-regular-scraper/tree/01aad0ac748711fd328343f8c86f0f1faaea8291) |
| Formatted | run [47580065115](https://github.com/govbot-archive/az-57th-1st-regular/actions/runs/47580065115), Govbot's formatter (`actions/format`) at [`2ae63c85`](https://github.com/chihacknight/govbot/tree/2ae63c850a0c5ea8ad389a6506f8bb1ae6a8562e) |
| Moved here | 2026-12-07: this repo from `govbot-data/az-57th-1st-regular`, the scraper repo from `govbot-openstates-scrapers/az-57th-1st-regular-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a one-off pair ([chihacknight/govbot#337](https://github.com/chihacknight/govbot/pull/337)); `jurisdictions.py apply`
  created `govbot-openstates-scrapers/az-57th-1st-regular-scraper` and `govbot-data/az-57th-1st-regular`.
- One manual scrape ran after the session had ended, and the formatter wrote its bills into the repo.
  `first_seen` says when Govbot saw an item, not when it happened (every action and vote carries its own date):
  2026-12-05 throughout.
- The extract-text workflow then downloaded each bill's text and extracted it into `files/`.
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.
- Earlier runs (from 2026-11-29) failed before scraping anything ("Session ID not in bill list"); the run above is the first that worked.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).

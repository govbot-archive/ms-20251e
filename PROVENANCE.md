# Provenance: Mississippi 2025 First Extraordinary Session

This repo is the archive of one finished legislative session: **Mississippi 2025 First Extraordinary Session**
(OpenStates session id `20251E`, 2025-05-28 to 2025-06-06). It holds only that session's folder:

    country:us/state:ms/sessions/20251E/

| | |
|---|---|
| Bills | 106 |
| Files | 315 |
| Bills with roll-call votes | 103 |
| OpenStates' count when copied | 106 (API 2026-11-28) |
| Source | the raw history: [`govbot-history/ms-legislation-scraper`](https://github.com/govbot-history/ms-legislation-scraper) |
| Source commit | [`b9eb2b0b517be74e6143f3a98fd48f4775ad2e2a`](https://github.com/govbot-history/ms-legislation-scraper/tree/b9eb2b0b517be74e6143f3a98fd48f4775ad2e2a) (2026-01-06T08:32:04+00:00) |
| Built on | 2026-11-29 |

**How it was built**

- The source commit above is the last scrape that held this session. Its `_data/ms/` was formatted
  by Govbot's formatter (`actions/format/main.py`, govbot main at [`c254de996cd164a123d0a7739968c4c5d13cc50a`](https://github.com/chihacknight/govbot/tree/c254de996cd164a123d0a7739968c4c5d13cc50a)) into an empty repo.
- `backfill_logs.py` then replayed every scrape in the source repo (274 scrapes), so
  **`first_seen` = the date of the first scrape that had the item**.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).

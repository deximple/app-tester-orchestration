# example-app recruitment posting log

Owner tester agent: `tester-agent-a` (drafts only)
Poster: `coordinator-agent` (only the coordinator posts or comments on Reddit)
Reddit limits: 1 new post per 72 h across all apps; same subreddit 7-day gap;
3 to 5 comments/day at irregular 15 to 30+ min gaps; no copy-paste.
Logged-out liveness check before writing. Filter/shadowban sign: 72 h full stop.

Status values: `draft`, `awaiting human approval`, `approved`, `posted`,
`removed by filter`, `skipped`.

| Time (local) | Channel | Language | Account (placeholder) | URL / title | Type | Status | Notes |
|---|---|---|---|---|---|---|---|
| 2026-01-01 09:00 KST | — | — | — | — | setup | — | Log created. No posting. |
| 2026-01-01 10:00 KST | Reddit r/example_subreddit | en | @example_user | "Testers wanted: example-app" | post draft | awaiting human approval | Draft by tester-agent-a in `drafts/`. |
| 2026-01-01 18:00 KST | Reddit r/example_subreddit | en | @example_user | https://www.reddit.com/r/example_subreddit/comments/example_id/ | post | posted | Posted by coordinator after approval. Logged-out check: visible. |
| 2026-01-02 09:30 KST | community board (domestic) | ko | @example_user | board post (id omitted) | comment draft | draft | One language per post. |
| 2026-01-02 10:00 KST | Reddit | — | @example_user | — | liveness check (logged out) | ok | Account and last post visible. |

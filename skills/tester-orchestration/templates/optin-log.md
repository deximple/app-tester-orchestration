# example-app opt-in log

App: example-app (`com.example.app`)
Opt-in link: https://play.google.com/apps/testing/com.example.app
Tester list: Google Group `example-app-testers`
Owner tester agent: `tester-agent-a`
Target: 12 opted-in testers held for 14 consecutive days; aim ~20; cap 100.
The 14-day clock starts only after 12 opt-ins are confirmed.

Status values: `not started`, `running (day N/14)`, `complete`, `unverified`.

| Time (local) | List type | List members | Opted-in / active testers | 14-day clock | Source (verified / reported) | Notes |
|---|---|---|---|---|---|---|
| 2026-01-01 09:00 KST | — | — | — | not started | verified | Log created. No console change, no posting, no contact. |
| 2026-01-01 13:00 KST | Google Group `example-app-testers` | 10 | unverified | not started | verified | Patrol: 2 new comments on recruitment post. |
| 2026-01-02 09:00 KST | Google Group `example-app-testers` | 15 | 12 (console checklist) | running (day 1/14), expected end 2026-01-15 | verified | 12 reached. Clock started. |
| 2026-01-02 13:00 KST | — | — | 12 | running (day 1/14) | reported by tester-agent-a | Not re-checked this cycle. |

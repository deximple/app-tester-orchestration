# example-app reciprocal test log

Owner tester agent: `tester-agent-a`
Rules: stop proposing reciprocal tests at 20 accepted, stop accepting at 30;
then one-way testers only. Exclude paid apps, adult apps, and rating-only
requests. Do not reinstall a partner app another tester agent already
installed; share its keep-until date instead.

## Exchange log

| Time (local) | Partner / app | Package | Channel | Installed | Keep until | Status | Notes |
|---|---|---|---|---|---|---|---|
| 2026-01-01 09:00 KST | — | — | — | — | — | setup | No exchanges yet. |
| 2026-01-01 14:30 KST | @example_user / partner-app-a | com.example.partnera | Reddit r/example_subreddit | — | — | request, reply draft pending | Partner asks for a reciprocal test. Draft sent to coordinator. |
| 2026-01-01 20:45 KST | @example_user / partner-app-a | com.example.partnera | Reddit r/example_subreddit | 2026-01-01 20:45 KST | 2026-01-15 20:45 KST (install + 14 days) | installed, launched once | Accepted by human owner. Free install only, no payment. |
| 2026-01-02 10:00 KST | @example_partner_b / partner-app-b | com.example.partnerb | community board | 2026-01-02 09:40 KST | 2026-01-16 09:40 KST | already installed by tester-agent-b | Not reinstalled. Keep-until shared. |
| 2026-01-02 11:00 KST | @example_partner_c / partner-app-c | com.example.partnerc | community board | — | — | declined | Rating-only request. Excluded from tally. |

## Reciprocal acceptance tally

- Accepted total: 2 (2026-01-02 11:00 KST)
- Pending (test page unavailable, not promised): 0
- Declined (excluded): 1
- Thresholds: propose stops at 20, accept stops at 30.

## Test phone window (shared phone)

| Time (local) | Reciprocal apps in 14-day window | Expired (propose deletion) | Unclear / extended / ends today (keep) | Notes |
|---|---|---|---|---|
| 2026-01-02 11:00 KST | 2 | 0 | 0 | Count via adb, read-only. Cap 100. |

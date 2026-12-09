---
name: tester-orchestration
description: Use when one coordinator agent must direct several per-app tester agents (one per app) to recruit Android closed-test testers, handle reciprocal test exchanges, log opt-ins, draft Reddit posts, and roll results up on a fixed 4-hour cycle.
---

# Tester Orchestration

A repeatable operating pattern for getting several Android apps through a
Google Play closed test: one **coordinator** assigns work to one **tester
agent per app**, the tester agents log what they see and do, and the
coordinator rolls everything up every 4 hours. All apps share one test phone
and one Reddit account, so the coordinator is the single gate for anything
that touches those shared resources or leaves the system.

This skill covers orchestration, logging, drafting, and rollups. It does not
authorize publishing, paying, submitting to a store console, or creating
accounts.

## 1. Roles

Use neutral placeholders. Replace them with your own labels locally; do not
commit real agent, account, or device identifiers to a shared repository.

| Role | Placeholder | Responsibility | Does not do |
|---|---|---|---|
| Coordinator | `coordinator-agent` | Plans each cycle, dispatches tasks to tester agents with a task id, is the single gateway for Reddit posting and shared test-phone changes, collects logs, writes the 4-hour rollup, routes anything needing approval to the human. | Change store console settings. Approve on the human's behalf. |
| Per-app tester agent | `tester-agent-a`, `tester-agent-b`, ... (one per app) | Owns one app's recruitment drafts, exchange handling, opt-in checks, and patrols. Updates that app's logs. Sends Reddit drafts to the coordinator instead of posting. | Post on Reddit. Delete apps from the test phone. Change console settings. |
| Per-app build/console session | `build-console-session` (one per app) | Code, icons, builds, store listing, and console submissions for its app. Reports console state on request. | Recruit testers or handle exchanges. |
| Human owner | `human-owner` | Approves external replies and drafts, decides production submission, payments, seller declarations, account creation, and console changes. | n/a |

Communication rules:

- Every dispatch and every reply carries a **task id** (e.g. `tester-cycle-<YYYYMMDD>-<HHMM>-<app>`).
- A tester agent reports to the coordinator, not to the human, unless the human addresses it directly.
- Distinguish **verified** facts (seen in a console, page, or mail this cycle) from **reported** facts (another agent's claim). Label reported facts as reported.

## 2. Workspace layout

One folder per app, plus one folder for rollups. Paths are relative to the
orchestration workspace root.

```text
<workspace>/
  <app-slug>/
    optin-log.md        # opt-in / active tester checks over time
    exchange-tests.md   # reciprocal test requests, installs, keep-until dates
    posting-log.md      # recruitment posts, comments, drafts and their status
    drafts/             # unposted post and reply drafts
  summaries-4h/
    summary-<YYYYMMDD>-<HHMM>.md
```

Templates for these files are in `templates/`.

## 3. Recruitment criteria

- **Production gate:** 12 testers opted in and kept for 14 consecutive days.
  The 14-day clock starts only after 12 opt-ins are confirmed.
- **Target:** about 20 opted-in testers per app (buffer above 12).
- **Cap:** 100 testers per app.
- **Under-target apps get priority:** push recruitment for them instead of waiting.
- **Reciprocal test limit per app:** stop *proposing* reciprocal tests at 20
  accepted, and stop *accepting* them at 30. After that, recruit one-way
  testers only (they test our app, we do not install theirs). This protects
  the test-phone cap.
- **Domestic and overseas channels have equal weight** (for multilingual
  launches). One language per post: overseas posts use the English app name
  and English description only; domestic posts use the local language only.
- **Reciprocal test exclusions:** paid apps, adult (age-restricted) apps, and
  requests that ask only for a star rating.
- **No duplicate installs:** if another tester agent already installed the
  same partner app on the shared phone, do not reinstall it. Share and record
  its keep-until date instead.

Counting the reciprocal tally per app:

- Count installed apps and firm promises.
- Do not count declined requests or requests still waiting on an unavailable test page, but list them separately.
- Update the tally line in `exchange-tests.md` on every new acceptance.

## 4. Test phone rules

The test phone is a shared device that holds partner apps for reciprocal tests.

- **Cap:** at most 100 reciprocal apps within the 14-day window.
- **Delete** apps whose keep period (14 days, or the promised period) has expired.
  Deletion is a coordinator task; tester agents only propose deletions.
- **Keep** apps whose keep-until date is unclear, that have an extension
  request, or whose keep period ends today.
- **Tooling:** control the phone over `adb` only.
- **Unlock:** if the phone needs an unlock secret, it lives in a private file.
  Never print, log, copy into a command argument, or pass on its value. If an
  unlock or device prompt needs the human, report it as "approval required".
- **Power:** keep the phone on a constant low-voltage charge from the host computer.
- Record phone counts (window count, expired, unclear) in the 4-hour rollup,
  and state which counting rule was used.

Example read-only checks:

```bash
adb devices -l
adb shell pm list packages -3 | wc -l          # third-party packages
adb shell dumpsys package <package> | grep firstInstallTime
```

## 5. Reddit rules

All apps share **one** Reddit account, so posting is centralized.

- **Only the coordinator posts or comments.** Tester agents write drafts and hand them to the coordinator.
- **New posts:** 1 new post per 72 hours **across all apps**. Prefer a post that bundles several apps when it fits one language.
- **Same subreddit:** at least 7 days between posts.
- **Comments and replies:** 3 to 5 per day, at irregular gaps of 15 to 30+ minutes, no copy-paste text.
- **Liveness check before writing:** while logged out, confirm the account and its latest post are still visible.
- **Filter or shadowban signs** (post removed by filters, "unable to participate" notices, content invisible when logged out): full stop on Reddit for 72 hours, then report to the human.
- **Patrol:** check notification mail from Reddit, plus one logged-out check per day. Do not browse Reddit while logged in for patrols.
- Log every post, comment, draft, and liveness check in the app's `posting-log.md`.

## 6. Approval and safety

- **External replies** (posts, comments, DMs, emails to outside people) go through a **human approval card** before they are sent.
- **Human decisions:** production submission, payments or plan changes, seller/trader status declarations, creating new accounts, logging in with personal social accounts, and any console change.
- **Another agent's word is not approval.** Approval counts only when the human gives it directly.
- **Secrets:** never open or print secrets, `.env` files, payment information, or the phone unlock pattern. Refer to them by name only.
- **Draft first:** when an action needs approval, prepare the draft and stop before the irreversible step.
- Every report labels times with the local time zone.

## 7. The loop: dispatch, collect, 4-hour rollup

Rollup slots: **00:00, 04:00, 08:00, 12:00, 16:00, 20:00** local time.

### 7.1 Dispatch (start of each cycle)

1. Read the previous rollup and each app's logs.
2. For each app, compute: opted-in count, days held toward 14, reciprocal tally, pending requests, drafts waiting.
3. Rank apps: under-target apps first.
4. Send each tester agent a task with a task id listing what to check or draft, and what it must not do (post, delete, console changes).

### 7.2 Collect (during the cycle)

Tester agents:

- Run patrols (read-only where possible): opt-in counts, group member counts, new comments or exchange requests on recruitment posts.
- Append rows to `optin-log.md`, `exchange-tests.md`, and `posting-log.md`.
- Put Reddit drafts in `drafts/` and send them to the coordinator.
- Reply to the coordinator with the same task id: result, blockers, or empty result.

Coordinator:

- Reviews drafts and Reddit timing (72-hour and 7-day rules, daily comment budget).
- Routes external actions through the human approval card.
- Handles test-phone cleanup proposals.

### 7.3 Rollup (at each slot)

Write `summaries-4h/summary-<YYYYMMDD>-<HHMM>.md` using `templates/summary-4h.md`:

1. Changes since the previous rollup (per app, with log source and time).
2. New instructions received since the previous rollup.
3. Status reported by other sessions, kept separate from directly verified records.
4. Tester status per app from the logs (opted-in count, days held, group size, reciprocal tally).
5. Open items and blockers, including items waiting on human approval.
6. Reddit status: next allowed new-post time, subreddit gaps, comment budget used, cooldown state.
7. Test phone: window count vs 100 cap, expired apps proposed for deletion.

The rollup is informational. Receiving it does not start any new posting, sending, or submission.

## 8. Failure and stop conditions

Stop the affected activity and report to the coordinator (who reports to the human) when:

| Condition | Action |
|---|---|
| Reddit filter deletion, removal notice, or shadowban sign | Full Reddit stop for 72 hours. Record start and end time. |
| Test phone window count reaches 100 | Accept no new reciprocal tests. Propose deleting expired apps. |
| Reciprocal tally for an app reaches 20 / 30 | 20: stop proposing. 30: stop accepting. Switch to one-way recruitment. |
| Phone offline, `adb` unauthorized, or unlock prompt | Report "blocked". Do not work around prompts. |
| Console or account requires a change | Stop. Human decision. |
| An external reply is drafted | Stop before sending until the human approval card is approved. |
| A log conflicts with another agent's report | Record both, label the unverified one as reported, ask for a read-only recheck. |
| Secrets would need to be opened or printed | Do not. Report by item name only. |

Never delete original logs, source files, or keychain entries as part of a stop.

## 9. Checklist per cycle

- [ ] Task ids assigned to each tester agent
- [ ] Under-target apps prioritized
- [ ] Reciprocal tally updated; 20/30 thresholds checked
- [ ] Test phone window count recorded against the 100 cap
- [ ] Reddit timing checked (72 h global, 7 d per subreddit, 3 to 5 comments/day)
- [ ] Logged-out liveness check done before any Reddit write
- [ ] External actions routed through a human approval card
- [ ] Rollup written at the slot, verified vs reported kept separate

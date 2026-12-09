# tester-orchestration

An agent skill for coordinating several per-app tester agents through Android
closed-test recruitment: reciprocal test exchanges, opt-in logging, Reddit
drafting, and 4-hour rollups, with human approval gates for anything external.

## Contents

```text
tester-orchestration/
  SKILL.md                      # the skill: roles, rules, loop, stop conditions
  README.md
  templates/
    optin-log.md                # per-app opt-in checks
    exchange-tests.md           # per-app reciprocal tests and tally
    posting-log.md              # per-app recruitment posts, comments, drafts
    summary-4h.md               # 4-hour rollup
```

## Install

Copy the folder into your agent's skills directory, for example:

```bash
cp -R tester-orchestration ~/.agents/skills/
```

Other tools read skills from their own directories (for example
`~/.claude/skills` or `~/.gemini/config/skills`). You can copy the folder
there or symlink it to the shared location:

```bash
ln -s ~/.agents/skills/tester-orchestration ~/.claude/skills/tester-orchestration
```

Then copy the templates into your per-app workspace folders and replace the
placeholders (`example-app`, `com.example.app`, `tester-agent-a`,
`@example_user`) with your own labels.

## Privacy

All names in this repository are placeholders. Do not commit real account
names, emails, device serials, unlock secrets, package names of private apps,
or payment information.

# Rules

<!-- canon:issue-format v4 -->
## Items are GitHub issues

Shared rules from platform canon (`~/git/personal/platform/canon/rules.toml`). Change them there, never here.

- **R-issue-item:** An item is a GitHub issue of this repo, never a file: the repo has no `docs/TODO.md`. The issue number is the ID, `#57` here and `<repo>#57` across repos. An old ID with a letter is the same number: the old items were loaded in order, so `P51` is `#51`. A commit names its item with `Refs #57`, never `Closes #57`: the script closes the issue with its last comment. A done item still gets its entry in `docs/features.md`, with `#57` (`R-features`), when the repo keeps one. A repo without it says in its `CLAUDE.md` where a done item goes.
- **R-issue-criteria:** The body has `## Why`, `## Context`, `## Out of scope` (or `none`) and `## Acceptance criteria`. A criterion is a numbered box with two lines under it, `Check:` (the command to run, or what to look at and where) and `By:` (`test`, `script`, `agent`, `human` or `device`). A criterion that changes code has one `test` or `script` check at least. An agent never ticks a `human` or `device` criterion. A number is never reused: a dropped criterion is struck through. `/dev-kit:issue` (in platform or a wiki, `/platform:intake`) writes the issue and has the criteria checked, `issues.py create` refuses a body without the form. An issue with criteria missing or not in the form has the label `needs-criteria`: they are written before the build.
- **R-issue-labels:** The labels are the ones in platform's `canon/labels.toml`, made by `issues.py labels <repo> --apply`. An open issue with no `long-term` and no `on-hold` label is short term. `in-progress` while an agent or Yvan works on it, `blocked` when it can't go on (a comment says on what).
- **R-issue-flow:** An issue is closed as completed when its change is on the default branch and pushed, not before: no state between landed and closed. A dropped item is closed as not planned. The issue's timeline is its log: no log file.
- **R-issue-comments:** The review of a run goes on its issue as comments that only platform's `fanout.py` posts and changes, each with a `<!-- platform:` marker on its first line. An agent never comments on an issue and never sets or removes a label. `approved` and `needs-changes` are Yvan's: `approved` lands the change only when he set it after the review held its last commit, `needs-changes` resumes it with his comments since then.
- **R-gh-personal:** In a personal repo the GitHub command is `ghp` (`~/bin/ghp`: `gh` as the personal account, whatever account is active), never a plain `gh`, and never `gh auth switch`, which changes the account of the work sessions too. The `platform` plugin's hook blocks both.
<!-- /canon -->

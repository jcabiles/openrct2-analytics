# Review ledger: trimming the park-company roadmap (2026-12-08)

Bottom line: one blind Codex Sol review (high effort) failed the first trimmed draft; 10 findings were accepted in full or in part, 1 part was rejected, and 2 optional findings were taken. The revised draft carries every accepted fix. The first Codex run could not read its inputs and returned no review of the draft.

| # | Severity | Finding | Status | How it was settled |
|---|---|---|---|---|
| 1 | blocking | The release and its acceptance test name different data; the publishing decision was dropped | accepted | Restored "Decide what the public repository holds and how the company build is published"; the release gate keeps the sample build and the company release as two checks |
| 2 | blocking | The Linux CI job skips pytest, so a green job proves nothing | accepted in part | Pass/fail now needs a CI run that executes pytest; the account-setup remark was rejected as not roadmap work |
| 3 | blocking | NOW builds sit on untested assumptions | accepted in part | Added the rule that an untested item runs its cheapest test first and alone; NOW order kept, because the project owner approved it; the two-parks site item now waits on one real overlapping month |
| 4 | should-fix | The dbt move lost the YAML migration, probe reruns and a correct measure | accepted | Restored; the install test on macOS and Linux goes first; failure keeps 1.11 and is recorded |
| 5 | should-fix | Launcher order and the fallback are ambiguous | accepted | Restored the fallback ruling and the site section's path if the no-Terminal work returns to framing; added no-gos |
| 6 | should-fix | Dropped acceptance conditions | accepted | Restored the lock release before the last prompt, the dashboard guarantee, the 2005 start-year floor test, the missing-snapshot stop and the year-2 failure case |
| 7 | should-fix | Owner-check evidence lost | accepted | Restored the notes comparison and after-play result; three owner checks given explicit open lines |
| 8 | should-fix | Open data rules dropped | accepted | Restored each rule with its trigger |
| 9 | should-fix | The brief's finance outcome only partly carried | accepted | Dashboard check for profit beside visits and rating; ledger identity and thresholds carried into the v1.1 items |
| 10 | should-fix | Some NOW checks cannot fail | accepted in part | Expected results added; release slices not restructured |
| 11 | optional | Open backlog entries dropped | taken | Listed in one backlog line |
| 12 | optional | Dashboard control redesign sits in NOW | taken | Moved to the backlog; the executive-view decision stays with its brainstorm |

Raw reports: `docs/ai-dlc/reviews/park-company-trim-2-sol.md` (the first run's report, which could not read the draft, is not kept).

# Weekly report

## Week ending 28 December 2026

Covers 21 to 28 December. Earlier weeks are in #42, #52, #54, #56, #57, #59 and #61, which are all still open, so this file does not exist on main yet. #56, #57, #59 and #61 each add this same file, so whichever is merged first will make the others conflict. Merge them in order, then rebase this PR and keep every section.

Agent work in the week: #63 (scout log, opened 27 December, nothing adopted) and a pushed branch `agent/scoreboard-2026-12-23` that has no PR. #62 (scout log, 20 December) falls just outside the window and is still open. No builder PR was opened. The builder correctly stayed idle under step 1 of the playbook, because #43 and #44 have been open and unchanged for 56 and 54 days.

### Score movement

| | Main, 1 November | Committed on main | Re-run on 23 December (not on main) |
| --- | --- | --- | --- |
| Apps converted | 8 of 10 | 8 of 10 | 8 of 10 |
| Strings moved | 5600 | 5600 | 5600 |
| English left behind | 1043 | 1043 | 1043 |
| String coverage | 84% | 84% | 84% |
| New type errors | 76 (taxonomy) | 76 | 76 |
| Builds after converting | 6 of 6 | 6 of 6 | 6 of 6 |
| Passes `--finish` | 3 of 8 | 3 of 8 | 0 of 8 |

The score on main did not move and has not moved since 1 November, eight weeks ago. There have been no commits on main since 4 December other than bench results. I did not re-run the proof suite today, so the first two columns are the committed scoreboard.

The 23 December re-run on the unmerged branch shows `--finish` at 0 of 8, down from 3 of 8, with every finish cell reading `-` (not run) instead of yes or no. The commit says "no fix". Nothing in convert changed, so this is almost certainly the environment and not a regression: the playbook already warns that four suites need Playwright, and CI currently fails with `Playwright does not support chromium on ubuntu26.04-x64` (see the comment on #56). That branch must not be merged as it stands, because it would record a drop that was not measured honestly. Treat the 3 of 8 on main as the last real figure.

### Biggest problem

Nothing in the agent queue has been reviewed for eight weeks. Sixteen agent PRs are open (#42, #43, #44, #51, #52, #53, #54, #55, #56, #57, #58, #59, #60, #61, #62 and #63), no agent PR has been merged since #36 on 1 November, and none has a human comment or review. The only non-bot comments are the CI notes on #54 and #56. The two PRs that can raise the score, #43 and #44, are the oldest and sit behind documentation PRs. Separately, the proof run cannot currently measure `--finish` in the agent environment, so even a merged fix would not show up in the score until Playwright works.

### Other findings

1. Rules check: #63 changes only `docs/agent/scout-log.md`. It does not touch `apps/site`, `packages/starter`, `packages/proof/apps.json` or a bar, and it deletes no test. The 23 December branch changes only the scoreboard. It does not loosen the scanner, but it does lower a published number without a cause, which a person should look at. No rule was broken.
2. #63 could not reach cldr.unicode.org, so the dirham symbol data was not checked. That is the second scout in a row with a blocked host.
3. Postcss 8.5.35 is still out while #58 (8.5.34) and #51 (8.5.32) remain open. Close #51 if you take #58.
4. The proposals from earlier weeks (do not open another routine PR while the last one is unreviewed, push superseding releases to the existing PR branch, and name the four suites that need Playwright) have still not been applied, because #54 edits the same playbook lines. I opened this PR because the schedule says to.

### Proposed playbook changes

I have not edited `docs/agent/playbook.md` here, because #54 already changes the same lines. These are for a person to apply after #54 is handled.

1. Add to the Daily builder, step 5: "If the proof run cannot execute `--finish`, do not commit a scoreboard that shows it as not run. Keep the last measured figure and say what failed." This would have stopped the 23 December branch.
2. Add to Weekly scout and Weekly retro: "If the previous PR from this routine is still open and unreviewed, do not open another. Append to its branch, or send a notification and stop."
3. Add to Setup: name the four suites that need Playwright and the Ubuntu 26.04 failure, so builders can report them as known failures.
4. Add to Weekly scout: "If a host is blocked, say so once in the notification, not only in the log."

### For a person to decide

- Allow Playwright on the CI runner. Main already pins CI runners to Ubuntu 24.04, but the agent sandbox still fails or accept that `--finish` cannot be measured by the agent.
- Do not merge `agent/scoreboard-2026-12-23`. Delete the branch or re-run it with a working browser.
- Merge or close #43 and #44 first, then run `npm run proof -w @dualkit/proof -- --finish` and commit the scoreboard.
- Merge or close the documentation PRs, and decide whether to pause the retro and scout routines until the queue is cleared.

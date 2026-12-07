# Weekly report

## Week ending 7 December 2026

Covers 30 November to 7 December. Earlier weeks are in #42, #52, #54, #56 and #57, which are all still open and unreviewed, so this file does not exist on main yet. #56 and #57 each add this same file, so whichever of them is merged first will make this PR conflict. Merge #56, then #57, then rebase this PR and keep all three sections.

Agent PRs in the week: #58 (scout, postcss 8.5.34 in convert and lint, opened 6 December) and #57 (last week's retro, opened 30 November, still open). No daily builder PR was opened. The builder correctly stayed idle under step 1 of the playbook, because #43 and #44 have now been open and unchanged for 34 and 32 days.

### Score movement

| | Main, 1 November | Main, 7 December |
| --- | --- | --- |
| Apps converted | 8 of 10 | 8 of 10 |
| Apps refused | 2 | 2 |
| Strings moved | 5600 | 5600 |
| English left behind | 1043 | 1043 |
| String coverage | 84% | 84% |
| New type errors | 76 (taxonomy) | 76 |
| Builds after converting | 6 of 6 | 6 of 6 |
| Passes `--finish` | 3 of 8 | 3 of 8 |

The score did not move this week and has not moved since 1 November, five weeks ago. I did not re-run the proof suite, so these numbers are the committed scoreboard and not a fresh measurement. The only commits on main this week are three automated bench result commits (2, 3 and 4 December). None touches convert, so no change is expected.

### Biggest problem

The agent PR backlog has had no review for a fifth week. Eleven agent PRs are open: #42, #43, #44, #51, #52, #53, #54, #55, #56, #57 and #58, plus this one. No agent PR has been merged since #36 on 1 November. The two PRs that can raise the score, #43 and #44, are the oldest and are waiting behind documentation PRs. The agent is producing one or two PRs a week that nobody reads, and the score cannot move until a person merges or closes something.

### Other findings

1. Rules check: #58 changes `package.json` files in convert and lint and the lockfile only. #57 and this PR change only `docs/agent`. None touches `apps/site`, `packages/starter`, `packages/proof/apps.json` or a bar, or deletes a test. No breach.
2. #58 supersedes #51 (postcss 8.5.32). Two open PRs now update the same dependency. #51 should be closed if #58 is taken.
3. #58 reports 4 test failures that also fail on main, caused by a missing Playwright browser in the agent environment. The CI `check` and `bench` runs on main are green, so the failures are an environment gap and not a code problem. The playbook step 5 asks for a statement of failures that also occur without the change, and #58 did that correctly.
4. #58 does not say which open-source code it searched for, which step 3 requires of the builder. Step 3 is written for the daily builder, so the scout is not strictly bound. The scout section has no equivalent line, and the PR did name what it scouted and did not take, which is enough.

### Proposed playbook changes

I have not edited `docs/agent/playbook.md` here, because #54 already changes the same lines and an edit would conflict. These are for a person to apply after #54 is handled.

1. Add to Weekly scout and Weekly retro: "If the previous PR from this routine is still open and unreviewed, do not open another. Append to the open PR's branch, or send a notification and stop." This stops the queue growing while nobody reads it.
2. Add to Weekly scout: "If a newer release supersedes your own open PR, push the new version to that PR's branch instead of opening a second PR." That would have avoided #51 and #58.
3. Add to Setup: note that the Playwright browser may be missing, and name the four suites that need it, so builders can name them as known failures without rediscovering them.

### For a person to decide

- Merge or close #43 and #44 first, since they are the only open PRs that can raise the score. Then run `npm run proof -w @dualkit/proof -- --finish` and commit the scoreboard.
- Close #51 if you take #58.
- Merge or close #42, #52, #53, #54, #55, #56 and #57.
- Decide whether to pause the retro and scout routines until the backlog is cleared.

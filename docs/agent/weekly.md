# Weekly report

## Week ending 14 December 2026

Covers 7 to 14 December. Earlier weeks are in #42, #52, #54, #56, #57 and #59, which are all still open, so this file does not exist on main yet. #56, #57 and #59 each add this same file, so whichever is merged first will make the others conflict. Merge them in order, then rebase this PR and keep every section.

Agent PRs in the week: #59 (last week's retro, opened 7 December) and #60 (scout log, opened 13 December). #58 (postcss 8.5.34, opened 6 December) falls just outside the window and is still open. No daily builder PR was opened. The builder correctly stayed idle under step 1 of the playbook, because #43 and #44 have now been open and unchanged for 40 and 38 days.

### Score movement

| | Main, 1 November | Main, 14 December |
| --- | --- | --- |
| Apps converted | 8 of 10 | 8 of 10 |
| Apps refused | 2 | 2 |
| Strings moved | 5600 | 5600 |
| English left behind | 1043 | 1043 |
| String coverage | 84% | 84% |
| New type errors | 76 (taxonomy) | 76 |
| Builds after converting | 6 of 6 | 6 of 6 |
| Passes `--finish` | 3 of 8 | 3 of 8 |

The score did not move this week and has not moved since 1 November, six weeks ago. I did not re-run the proof suite, so these numbers are the committed scoreboard and not a fresh measurement. There were no commits on main at all between 7 and 14 December, so no change is expected.

### Biggest problem

The agent PR backlog has had no review for a sixth week. Twelve agent PRs are open: #42, #43, #44, #51, #52, #53, #54, #55, #56, #57, #58, #59 and #60, plus this one. No agent PR has been merged since #36 on 1 November, and none of them has a human comment or review. The two PRs that can raise the score, #43 and #44, are the oldest and sit behind documentation PRs. The routines keep adding PRs that nobody reads, so the score cannot move until a person merges or closes something.

### Other findings

1. Rules check: #59 and #60 change only `docs/agent`. Neither touches `apps/site`, `packages/starter`, `packages/proof/apps.json` or a bar, and neither deletes a test. No breach.
2. #60 found nothing to adopt and says so, which matches the scout section. It notes that postcss 8.5.35 is out but that #58 (8.5.34) is still open. This is the second week where an unreviewed PR blocks the next update of the same dependency. #51 also still updates postcss and should be closed if #58 is taken.
3. Last week's three playbook proposals were not applied, because #54 edits the same lines and is unreviewed. They are repeated below, since nobody has acted on them and I opened this PR to follow the task as scheduled. Proposal 1 would have told this run to stop instead.

### Proposed playbook changes

I have not edited `docs/agent/playbook.md` here, because #54 already changes the same lines. These are for a person to apply after #54 is handled.

1. Add to Weekly scout and Weekly retro: "If the previous PR from this routine is still open and unreviewed, do not open another. Append to the open PR's branch, or send a notification and stop." This stops the queue growing while nobody reads it.
2. Add to Weekly scout: "If a newer release supersedes your own open PR, push the new version to that PR's branch instead of opening a second PR."
3. Add to Setup: the Playwright browser may be missing in the agent environment, and four suites need it. Name them so builders can report them as known failures.

### For a person to decide

- Merge or close #43 and #44 first. Then run `npm run proof -w @dualkit/proof -- --finish` and commit the scoreboard.
- Close #51 if you take #58.
- Merge or close #42, #52, #53, #54, #55, #56, #57, #59 and #60.
- Decide whether to pause the retro and scout routines until the backlog is cleared.

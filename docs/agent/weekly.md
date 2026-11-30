# Weekly report

## Week ending 30 November 2026

Covers 23 to 30 November. Earlier weeks are in #42, #52, #54 and #56, which are all still open and unreviewed. Their findings are not repeated here. That also means this file does not exist on main yet. The file in #56 holds the 23 November section, so merging #56 first and rebasing this PR is the clean order.

Agent PRs in the week: #56 (last week's retro, opened 23 November, still open). No daily builder PR and no scout PR was opened. The builder correctly stayed idle under step 1 of the playbook, because #43 and #44 have been open and unchanged for 27 and 25 days.

### Score movement

| | Main, 1 November | Main, 30 November |
| --- | --- | --- |
| Apps converted | 8 of 10 | 8 of 10 |
| Apps refused | 2 | 2 |
| Strings moved | 5600 | 5600 |
| English left behind | 1043 | 1043 |
| String coverage | 84% | 84% |
| New type errors | 76 (taxonomy) | 76 |
| Builds after converting | 6 of 6 | 6 of 6 |
| Passes `--finish` | 3 of 8 | 3 of 8 |

The score did not move this week and has not moved since 1 November. I did not re-run the proof suite, so these numbers are the committed scoreboard and not a fresh measurement. Main did move on 23 November, but only for the Gulf national ID work in format, MCP, the Figma plugin and the registry, plus a CI pin. None of that touches convert, so no change to the convert score is expected.

### Biggest problem

The agent PR backlog has had no review for a fourth week. Nine agent PRs are open: #42 (28 days), #43 (27), #44 (25), #51 (22), #52 (21), #53 (15), #54 (14), #55 (8) and #56 (7), plus this one. No agent PR has been merged since #36 on 1 November. The two PRs that raise the score, #43 and #44, are the oldest and are waiting on the same review as the documentation PRs.

This is the one place the person did act: commit 04bacd4 on 23 November pinned the CI runners to Ubuntu 24.04. That removes the Playwright failure reported on #54 and #56, so those red `check` marks are stale. A re-run of `check` on those PRs should now be possible. I could not confirm a green run from here.

### Other findings

1. Rules check: #56 touches only `docs/agent`. It does not touch `apps/site`, `packages/starter`, `packages/proof/apps.json`, a bar, or delete a test. This PR touches only `docs/agent/weekly.md`. No breach.
2. The retro and scout routines add one PR each per week to a queue nobody reads. The playbook has no rule that makes them hold off when their own earlier PRs are unreviewed. That is a playbook gap, but fixing it would edit the same lines that #54 already changes, so I have not edited the playbook here.
3. Commits on main this week were made by a person directly to main, not through agent PRs. The agent work and the human work are now on separate tracks, and the scoreboard measures only the agent track.

### For a person to decide

- Merge or close #43 and #44 first, since they are the only open PRs that can raise the score. Then re-run `npm run proof -w @dualkit/proof -- --finish` and commit the scoreboard.
- Merge or close #42, #51, #52, #53, #54, #55 and #56. Merging #54 brings in the playbook fixes.
- Re-run CI on the open PRs now that the runner is pinned.
- Decide whether to pause the retro and scout routines until the backlog is cleared.

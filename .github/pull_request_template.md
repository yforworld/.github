## Summary

<!-- One paragraph: what changed and why. Reviewers should be able to grok the change without scrolling further. -->

## Changes

<!-- Bulleted list of meaningful changes. Skip trivia. -->
-
-

## Testing

<!-- Check off the items that apply to this repo's stack. Don't merge with an empty checklist. -->

- [ ] Tests pass locally for this repo's stack
- [ ] Lint clean
- [ ] Type check clean (where applicable)
- [ ] Security scan clean (Brakeman / npm audit / equivalent, where applicable)
- [ ] Manually verified the change does what it claims

## Linked ticket

<!--
IMPORTANT — GitHub auto-close magic syntax requirements (this is the most common workflow failure mode):

- Use bare `Closes #N` on its own line below.
- NOT `**Closes #N**` (markdown formatting breaks GitHub's parser).
- NOT "this fixes #N" or other prose.
- For multi-issue PRs, use one `Closes #N` line per issue.
- For cross-repo, use `owner/repo#N` AND verify the bot has write access — auto-close cross-repo often fails even with magic syntax, so manually close the issue if needed.
- After merging, verify the issue actually closed. If it didn't: gh issue close N --reason completed --comment "Fixed by #PR".

Reference: yforworld/yfor (workspace CLAUDE.md) → "Work Tracking — GitHub Project Board" section.
-->

Closes #

## Follow-ups

<!--
Two sub-sections, both required if the parent feature has any nearby work that wasn't done in this PR.

THE RULE: every bullet here either links a filed issue ("- X — #1234") or
documents an explicit non-feature decision with the reason ("- X — won't do
because Y"). "X is its own ticket" is NOT a ticket. File the issue before you
push the PR; if you can't categorise a bullet into one of these two buckets,
the PR description isn't ready.

If the PR has no nearby unbuilt work, delete this whole section.
-->

**Filed:**

<!-- Each bullet links a filed issue. Format: "- X — #1234" -->
-

**Decided not to do:**

<!-- Each bullet states the reason. Format: "- X — won't do because Y" -->
-

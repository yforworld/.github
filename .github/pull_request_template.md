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
Use a NON-closing `Refs #N` reference — NOT `Closes #N`.

Why: a merged ticket must land in the **In QA** column (open) for acceptance
testing, then close to Done only after QA passes. GitHub's `Closes #N` auto-close
fires on merge and sends the issue straight to Done, SKIPPING the QA gate. The
board's `auto-move-inqa` automation moves a `Refs #N` ticket to In QA on merge.

- Use bare `Refs #N` on its own line below (one per issue for multi-issue PRs).
- **Cross-repo: you MUST use `Refs owner/repo#N`** (e.g. `Refs yforworld/yfor-backend#123`).
  A bare `Refs #N` resolves within THIS repo and silently skips the real cross-repo
  ticket — it will never move. (This exact trap stranded a ticket; the automation
  now emits a warning, but the fix is to write the qualified ref.)
- Do NOT use `Closes #N` / `Fixes #N` — they auto-close to Done and skip In QA.

Reference: yforworld/yfor (workspace CLAUDE.md) → "Work Tracking — GitHub Project Board".
-->

Refs #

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

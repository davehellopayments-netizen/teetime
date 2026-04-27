---
description: Refresh HANDOFF.md from current session state and generate a kickoff prompt for the next session.
---

You are wrapping a session. Goal: produce documentation rich enough that the next session opens cold and is immediately productive, AND a kickoff prompt the user can paste into the next session.

This command does NOT commit. That's `/ship`'s job. Run `/handoff` first (while session context is fresh), then `/ship` (which picks up the doc updates).

## Step 1 — Inventory what happened

Survey the session:

- Read `git log origin/staging..HEAD --oneline` to see what's been committed locally
- Read `git status` and `git diff --stat` for uncommitted work
- Skim recent task list (`TaskList`) for what was completed vs deferred
- Note any decisions made, scope cuts, schema changes, env var additions, external service touchpoints

Produce a brief internal summary (don't show to user yet):
- Slice ID + title
- What shipped (bullet list)
- Schema/data changes
- New env vars or secrets added
- Deferred items
- Any open threads (failed verifications, half-done work, "we paused at X")

## Step 2 — Refresh `docs/HANDOFF.md`

Open `docs/HANDOFF.md` and update:

1. **Top line**: change "Written {old date} at end-of-session, post-{old slice}" to today's date and current slice.
2. **"Where we are"**: update the one-paragraph status. Include what's now feature-complete, what's paused, any new external dependencies.
3. **"What shipped this session"**: replace the prior section with a fresh writeup of this session's work. Be specific — file paths, design decisions, why-this-shape rationale. The next session reads this cold.
4. **"Past sessions"**: move the previous "What shipped" content into the past-sessions list as a one-line summary.
5. **"What ships today (cumulative)"**: add a one-line bullet for the new feature.
6. **"What's next"**: refresh the next-up list. If priorities shifted, reflect that.
7. **"Open threads"**: refresh the "known-but-not-yet-done" list with anything new.

## Step 3 — Generate the kickoff prompt

Append (or replace) the "Kickoff prompt for the next session" section at the bottom of `HANDOFF.md`. Format:

```markdown
## Kickoff prompt for the next session

> Starting **FNN — Title** (or **<work item>**). Read `docs/HANDOFF.md`, `docs/ROADMAP.md`, `docs/NORTH_STAR.md`, `docs/DECISIONS.md`, `docs/DEFERRALS.md`, `docs/UX_PRINCIPLES.md`, and `CLAUDE.md`. {One-paragraph context: what this work is, why now, what's already in place.}
>
> Before any code, let's confirm the design shape:
>
> 1. **Surface.** {Where does this feature live in the UI? What's the closest precedent?}
> 2. **Fields / inputs.** {What does the user provide?}
> 3. **Eligibility.** {When is this action available? Any state guards?}
> 4. **Data path.** {What writes happen? In what order?}
> 5. **UX check.** {Apply UX_PRINCIPLES — recognition over recall, WHAT/WHY/HOW, no engineer-speak, live preview where relevant.}
> 6. **Out of scope / deferrals.** {What are we explicitly NOT building? What's the trigger to revisit?}
>
> Push back on anything in the ROADMAP spec that doesn't make sense. Scope the slice, confirm deferrals, then branch off staging.
```

The kickoff prompt should be **specific to whatever's next**, not generic. If `What's next` lists multiple options, generate a primary kickoff for the most-likely-next and a one-line note about alternatives.

## Step 4 — Tell the user

Single short message to the user:

1. **Confirm `HANDOFF.md` is updated.** Brief recap of the new content.
2. **Show them the kickoff prompt.** Copy-paste ready.
3. **Remind them: start a new Claude Code session for the next slice.** Per `CLAUDE.md` "one session per feature/branch" rule. Paste the kickoff prompt as the first message in the new session.
4. **Suggest running `/ship` next** if there are uncommitted doc changes (which there will be after this command runs).

Don't commit. Don't push. The user runs `/ship` next, or commits manually.

## Edge cases

- **No commits yet this session** (we've only been talking design): still update HANDOFF if any state changed (decisions made, deferrals identified). The kickoff prompt for the next session should be the design-shape prompt for the same upcoming slice.
- **Session spans multiple slices** (rare — violates the "one session per feature" rule, but it happens): produce a multi-section "What shipped" with one block per slice, and a kickoff prompt for whichever is next.
- **Session was just a discussion / planning** (no code, no docs): don't fabricate updates. Maybe just refresh the kickoff prompt and tell the user "no doc updates needed; here's the prompt for next session."

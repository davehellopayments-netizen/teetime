---
description: Run the slice close-out ritual — verify, update docs, commit, push, PR.
---

You are wrapping a feature slice. Run the close-out flow defined in `CLAUDE.md` per-slice ceremony. Don't skip steps — the ceremony exists because each step has caught a real issue at least once.

## Pre-flight

Before doing anything, confirm with the user:

1. **What slice is being shipped?** Get the FNN identifier and a one-line description. If they don't volunteer it, ask. (For docs-only PRs out of `/discovery`, use the format `docs: discovery drafts` and skip the FNN.)
2. **Any deferred scope worth logging?** Walk through the conversation; identify anything we explicitly chose not to do, with rationale + revisit trigger. These belong in `docs/DEFERRALS.md`.
3. **Any decisions made worth logging?** Anything that would surprise a future contributor (or future-you) — schema choices, vendor choices, code-organization choices. These belong in `docs/DECISIONS.md`.

If the user says "just ship it" without these, push back gently and ask — losing this context now means it's gone forever. Don't proceed until 1-3 are answered or the user explicitly waives them.

## Verify

Run whatever the project's verification commands are. Read `CLAUDE.md` § "Verify" for the canonical list. Common shapes:

- TypeScript / Next.js: `npx tsc --noEmit && npx next build`
- Node + tests: `npm test && npm run build` (if present)
- Python: `pytest` (if present), `ruff check` or `flake8` (if present)
- No build / no tests yet: skip and note in the PR body

If verification fails, **stop and report**. Don't try to "fix and ship in one step" — let the user decide whether the failure is a fix or a back-to-design moment.

## Update docs

In order, edit:

1. **`docs/ROADMAP.md`** — mark the slice ✅, list deliverables crisply.
2. **`docs/DECISIONS.md`** — append entries for anything from pre-flight #3.
3. **`docs/DEFERRALS.md`** — log every deferred item from pre-flight #2 with the standard format: Context · Reason to defer · Trigger to revisit · Roadmap home · Date deferred.
4. **`docs/HANDOFF.md`** — refresh "What shipped this session" + "What's next" + (if applicable) the kickoff prompt. (Tip: if you ran `/handoff` first, this is largely already done.)

## Commit

Stage explicitly — never `git add -A` (risk of staging secrets, build artifacts, IDE cruft):

```bash
git add <specific paths>
git commit -m "$(cat <<'EOF'
feat(fNN): one-line title

Body explaining the why. Wrap at ~72 chars. Group structurally —
"What it does" / "How it works" / "Why this shape" / "Out of scope" —
not chronologically.

Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>
EOF
)"
```

For docs-only PRs (e.g. discovery drafts), use `docs:` prefix instead of `feat(fNN):`.

If a pre-commit hook fails, **fix the underlying issue and create a new commit**. Never `--amend` after a hook failure — the commit didn't happen, so amending modifies the previous (likely unrelated) commit.

## Push + PR

```bash
git push -u origin feature/...
gh pr create --base staging --title "feat(FNN): ..." --body "$(cat <<'EOF'
## Summary
- crisp bullets

## Test plan
- [x] verification commands clean (or note "no build yet")
- [ ] specific manual smoke steps (e.g. "open localhost:3000, click X, confirm Y")

## Deferred (logged in DEFERRALS.md)
- ...

🤖 Generated with [Claude Code](https://claude.com/claude-code)
EOF
)"
```

PRs go to **`staging`**, never to `main` directly. The `staging → main` promotion is a separate PR after staging smoke-test (and, if there's deployed hosting, after the staging deploy looks healthy).

## Final report to user

Single short message:
- PR URL
- What's left for them to do (smoke flow, env vars to set, etc.)
- Brief recap of what's in `DEFERRALS.md` from this slice

No long ceremony. The PR body has the details.

## Edge cases

- **No remote configured.** If `git push` fails because there's no `origin`, stop and tell the user — they likely skipped Step 5 of `/setup`. Don't try to fix it on their behalf without checking.
- **`gh` not installed or not authed.** Same — stop and refer them back to `/setup` Steps 1 and 3.
- **Solo learner without a `staging` branch.** If `git push -u origin feature/...` works but `gh pr create --base staging` fails because `staging` doesn't exist, fall back to `--base main` and remind the user that the recommended pattern is `feature → staging → main`. Document the deviation in DECISIONS if they're choosing it deliberately.
- **No deferrals or decisions to log.** Fine — note that explicitly in the commit body so future-you knows it wasn't an oversight.

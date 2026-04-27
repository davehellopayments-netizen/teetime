# {{PRODUCT_NAME}} — CLAUDE.md

> **Template instructions (delete this block once `/discovery` has run and filled the placeholders).**
>
> This file is loaded into Claude's context every session. Keep it tight — it's the always-on instruction set, not the place for everything you know about the project.
>
> `/discovery` will replace `{{PLACEHOLDERS}}` with your product's specifics. Until then, the conventions below apply as written.

You're working in **{{PRODUCT_NAME}}**, {{ONE_LINE_DESCRIPTION}}.

This file is the working agreement between you (the developer) and Claude. The project's full vision lives in `docs/NORTH_STAR.md`, current state in `docs/HANDOFF.md`, the doc system explained in `docs/DOC_GUIDE.md`.

---

## Branching & deploy

- **Always**: `feature → staging → main`. Never PR straight to main.
- **Cut feature branch off staging before any edits**: `git fetch origin staging && git checkout -b feature/... origin/staging`. Don't edit on main, don't edit on staging.
- **Branch naming**: `feature/fNN-short-name` for feature slices, `docs/short-name` for docs-only PRs.
- **PR titles**: `feat(fNN): short description` for features, `docs: short description` for docs.
- **Hosting:** {{e.g. "local-only — no auto-deploy yet" / "Vercel auto-deploys staging + main on merge"}}. When hosting is wired, **never trigger a manual deploy after a PR merge** — let CI handle it.

## One session per feature/branch

Start a new Claude Code session when picking up a new feature, slice, or branch. Reasons:

- Context windows accumulate noise — old design conversations crowd out current ones.
- Tool result caches expire; a fresh start is cheaper than a stale long session.
- Clear handoff prompts force explicit framing of the work.

The `/handoff` command at session end produces the kickoff prompt that opens the next session. Use it.

## Per-slice ceremony

Every feature slice (FNN) follows the same close-out flow. The `/ship` command runs it:

1. **Verify**: run the project's verification commands (see "Verify" below). Both must pass clean.
2. **Update docs**:
   - `docs/ROADMAP.md` — mark the slice ✅, list deliverables.
   - `docs/DECISIONS.md` — append entries for any architectural choices made this slice.
   - `docs/DEFERRALS.md` — log every scope cut with context + trigger to revisit.
   - `docs/HANDOFF.md` — refresh the "What shipped this session" section so the next session can drop in cold.
3. **Commit** with HEREDOC format and `Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>`.
4. **Push + PR** `feature/... → staging`. PR body: Summary + Test plan + Deferred (if any).
5. **After staging smoke-test**: open a separate `staging → main` PR to promote.

## Verify

The verification commands for this project are:

```bash
{{e.g. "npx tsc --noEmit && npx next build" — fill in once /discovery picks the stack}}
```

If verification fails during `/ship`, **stop and report** — don't try to "fix and ship in one step."

## Task tracking

- Use the Task tools (`TaskCreate` / `TaskUpdate`) for any slice with 3+ steps.
- Mark `in_progress` **before** starting a task, `completed` immediately when done. Don't batch.
- Clean up stale tasks at the start of a new session (the prior session's tasks aren't automatically cleared).

## Subagent delegation

Use the `Agent` tool when:

- **Doc reading at session start** ("read HANDOFF + ROADMAP + NORTH_STAR + DECISIONS + DEFERRALS + UX_PRINCIPLES, summarize relevant to current slice"). Saves main context.
- **Codebase exploration spanning 3+ files.** Use the `Explore` subagent.
- **Verification work** ("run typecheck + build, report"). Pure execution, no judgment needed.

Don't use the `Agent` tool when:

- The work is a **design conversation** — the back-and-forth IS the design, handing it off loses your input.
- The implementation needs **cross-file judgment with course correction**. Subagent summaries gloss over those moments.
- The task is **smaller than the prompt to spawn it** — overhead beats win.

## Code conventions

- **No comments unless the WHY is non-obvious**: a hidden constraint, a subtle invariant, a workaround for a specific bug, a decision that would surprise a reader. If removing the comment wouldn't confuse a future reader, don't write it.
- **Don't explain WHAT the code does** — well-named identifiers do that. Don't reference the current task or callers ("used by X", "added for the Y flow") — those rot when the codebase evolves.
- **No premature abstraction**: 3 similar lines is better than a wrong abstraction. Don't design for hypothetical future requirements.
- **No defensive validation past system boundaries**: trust internal code and framework guarantees. Validate at user input + external API boundaries only.
- **No backwards-compat shims** (renamed `_unused` vars, `// removed` comments, re-exports of deleted types). If something's unused, delete it.
- **No emojis** in code or docs unless explicitly requested.

## UX principles

The product's competitive thesis is **UX simplification of {{DOMAIN}}.** Backend correctness is necessary but not sufficient. Apply these to every product decision:

- **Recognition over recall.** Never make a user know your terminology to pick the right option. Card selectors over jargon dropdowns.
- **WHAT / WHY / HOW.** Every screen leaves the user knowing what it does, why it's relevant to them, and how it helps them.
- **Show the outcome, not the configuration.** Live previews over "fill it out → save → navigate elsewhere to see."
- **No engineer-speak in user-facing copy.** Watch for: `slug`, `recurrence`, `cadence`, `webhook`, `idempotent`, `metadata`, `cron`, `id`. Re-cast in the user's mental-model terms.

Flag UX violations during design conversations, BEFORE building. Full canonical doc with worked examples: `docs/UX_PRINCIPLES.md`.

## Risky actions

The default permission posture is "ask before doing" for anything that affects shared state. Specifically, **always confirm before**:

- Force-push, `git reset --hard`, deleting branches, amending published commits
- Pushing code, opening/closing/merging PRs
- Adding/removing dependencies
- Anything that modifies CI/CD pipelines (when present)
- Any production deploy or production data write (when present)

When you encounter unfamiliar files, branches, or state — investigate before deleting or overwriting. May represent in-progress work.

---

## Doc map (read at session start)

Drop these into context when starting fresh; subagent for the read is fine:

| Doc | Source of truth for |
|-----|---------------------|
| `docs/HANDOFF.md` | Current state, what shipped last session, kickoff prompt for this session |
| `docs/ROADMAP.md` | Tier-by-tier progress, what's done, what's next |
| `docs/NORTH_STAR.md` | The full vision — what each tier exists for, what's out of scope |
| `docs/PRODUCT.md` | Product positioning — ICP, value prop, distribution, revenue |
| `docs/DECISIONS.md` | Append-only log of architectural decisions with revisit triggers |
| `docs/DEFERRALS.md` | Things explicitly not built yet, with rationale + revisit triggers |
| `docs/UX_PRINCIPLES.md` | The four UX rules applied to every screen, form, and copy decision |
| `docs/DOC_GUIDE.md` | What each doc is for; where things go |

## File shape pointers

The "spine" of the system — knowing these saves grep time. Fill in as the project grows.

| File | Role |
|------|------|
| {{e.g. lib/db.ts}} | {{e.g. "DB helpers. API surface for features."}} |
| {{e.g. components/Layout.tsx}} | {{e.g. "Top-level layout — every page renders inside it"}} |

---

## External services

(Fill in as you add them. For each: what it's used for, where the API key lives, where the docs are.)

| Service | Purpose | Where the key lives |
|---------|---------|---------------------|
| {{e.g. Stripe}} | {{e.g. "Payment processing"}} | {{e.g. ".secrets — STRIPE_SECRET_KEY"}} |

---

## Slash commands

Defined in `.claude/commands/`:

- `/setup` — **first-session only.** Verifies prerequisites, sets up git + GitHub, creates the `.secrets` file. Safe to re-run if a step needs revisiting.
- `/discovery` — **second-session only.** Structured discovery conversation that populates first-draft `NORTH_STAR.md`, `PRODUCT.md`, `ROADMAP.md`, `DECISIONS.md`, `DEFERRALS.md`, `HANDOFF.md` and fills in `CLAUDE.md` placeholders. No product code.
- `/ship` — slice close-out: verify, update docs, commit, push, PR.
- `/handoff` — session close: refresh HANDOFF.md from current state, generate kickoff prompt for next session.

Typical flow:
- **Session 1:** `/setup` → produces git wiring, GitHub repo, branches, first commit
- **Session 2:** `/discovery` → produces doc drafts → `/ship` (docs-only PR for review)
- **Session 3+ (per feature slice):** do the work → `/handoff` → `/ship`

Use `/ship` to wrap a slice. Use `/handoff` to wrap a session (often before `/ship`, since `/handoff`'s kickoff-prompt generation benefits from being run while the slice context is still fresh).

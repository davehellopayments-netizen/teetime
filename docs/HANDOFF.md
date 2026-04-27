# {{PRODUCT_NAME}} — State of the Project

> Empty template. `/discovery` will refresh the top blocks; `/handoff` keeps it current at end of every session. Drop this + `ROADMAP.md`, `NORTH_STAR.md`, `PRODUCT.md`, `DECISIONS.md`, `DEFERRALS.md`, `UX_PRINCIPLES.md`, and `CLAUDE.md` into a new Claude Code session and you're caught up.

Written {{DATE}} at end-of-session.

## Where we are

{{ONE_PARAGRAPH_STATUS}}

### What shipped this session

{{FILL_IN_AS_YOU_SHIP}}

### Past sessions

_(empty — pre-discovery)_

### What ships today (cumulative)

_(empty — pre-discovery)_

### What's next

_(fill in from ROADMAP.md after discovery)_

## Infra + workflow

- **Branching:** feature → staging → main. Never PR straight to main. Cut feature branch off staging before the first edit.
- **Hosting:** {{e.g. "local-only for now" / "Vercel auto-deploys on merge to staging and main"}}
- **Stack:** {{filled in by /discovery}}
- **External services:** {{LIST_OR_NONE_YET}}

## Architectural ground rules

Worth knowing before any feature work:

- See `CLAUDE.md` for the working conventions (branching, slice ceremony, code style, UX principles).
- See `docs/UX_PRINCIPLES.md` for the four UX rules applied to every screen, form, and copy decision.
- See `docs/DECISIONS.md` for the architectural choices that have been made and why.

## Open threads / known-but-not-yet-done

_(fill in as the product matures)_

## Kickoff prompt for the next session

_(after `/discovery` runs, this section is replaced with the kickoff prompt for the Tier 0 bootstrap session. After every subsequent slice, `/handoff` refreshes it for the next slice.)_

### First-session kickoff template (after `/setup`)

> Starting discovery for **{{PRODUCT_NAME}}**. I just finished `/setup` in the prior session — git is wired, GitHub repo is live, branching is set up. Read `CLAUDE.md`, `docs/DOC_GUIDE.md`, and `docs/UX_PRINCIPLES.md`, then run `/discovery`.

### Tier 0 bootstrap kickoff template (after `/discovery`)

> Starting **F00 — Tier 0 bootstrap**. Read `docs/HANDOFF.md`, `docs/ROADMAP.md`, `docs/NORTH_STAR.md`, `docs/DECISIONS.md`, `docs/UX_PRINCIPLES.md`, and `CLAUDE.md`.
>
> The discovery session decided on the stack (see DECISIONS.md). This session scaffolds the project: install dependencies, get the dev server running, confirm the verification commands in CLAUDE.md run clean, and (if applicable) make the first deploy.
>
> No product features yet — Tier 0 is purely "the project runs."
>
> Branch off staging before any edits: `git fetch origin staging && git checkout -b feature/f00-bootstrap origin/staging`.

# Doc guide

Cheat sheet for what each doc in this template is for, when to update it, and what *not* to put in it. If you find yourself unsure where to write something, this is the doc that resolves it.

---

## The docs at a glance

| Doc | Source of truth for | When to update |
|-----|---------------------|----------------|
| `docs/NORTH_STAR.md` | The full vision — every tier, every capability, what success looks like at maturity | When the vision genuinely changes (not when scope shifts within a tier) |
| `docs/PRODUCT.md` | Positioning — who it's for, what it does, why someone uses it, how it makes money | When the product's positioning, ICP, or revenue model changes |
| `docs/ROADMAP.md` | What's done, what's next, what's deferred. Tier-by-tier checklist | At the end of every slice (`/ship` updates this) |
| `docs/DECISIONS.md` | Append-only log of architectural choices + the *why* behind them | Whenever you make a choice future-you would want to remember the reasoning for |
| `docs/DEFERRALS.md` | Things you explicitly chose *not* to build, with the trigger to revisit | Whenever you scope something out — `/ship` and `/discovery` both prompt for this |
| `docs/HANDOFF.md` | "If I (or someone else) opened this project cold tomorrow, what would I need to know?" | At the end of every session (`/handoff` updates this) |
| `docs/UX_PRINCIPLES.md` | The four UX rules (recognition over recall, WHAT/WHY/HOW, show outcome, no engineer-speak) | Rarely — these are stable. If you find a fifth rule worth keeping, add it. |
| `docs/DOC_GUIDE.md` | This doc — what each doc is for | Almost never. If you add a new doc to the system, document it here. |

---

## Where things go (worked examples)

### "We decided to use SQLite instead of Postgres for v1."

→ `docs/DECISIONS.md` (with the *why*: "no users yet, local-only deployment, Postgres adds setup friction we don't need until we're hosting")

→ `docs/ROADMAP.md` "Infra decisions in place" block updates to reflect SQLite

→ Maybe a note in `docs/DEFERRALS.md` ("Postgres migration — when we deploy to hosting and need shared data")

### "We're not going to build user accounts in v1 — solo-user-mode only."

→ `docs/DEFERRALS.md` (with context, reason to defer, trigger to revisit, roadmap home)

→ `docs/PRODUCT.md` "Non-goals" updates

### "I just shipped the booking form."

→ `docs/ROADMAP.md` checks the box for that slice

→ `docs/HANDOFF.md` "What shipped this session" gets the writeup

→ Nothing in DECISIONS unless something surprising came up during the build

### "I realized the actual ICP is golf course operators, not golfers."

→ `docs/PRODUCT.md` "Who it's for (ICP)" updates

→ `docs/NORTH_STAR.md` may need revisiting — does the vision still hold?

→ `docs/DECISIONS.md` gets an entry: "ICP pivot — golf course operators, not golfers. Why: we found 0 golfers willing to switch from existing apps but 3 ops folks asking us to build for them."

### "Claude keeps forgetting we use 2-space indentation."

→ `CLAUDE.md` (a code convention is not a doc-system entry — it goes in the always-loaded context)

→ Or, even better, an `.editorconfig` file so Claude reads it automatically. Conventions enforced by tooling beat conventions enforced by memory.

---

## What NOT to put in docs

- **Code patterns / file paths** — these can be derived by reading the project. If a file path becomes load-bearing, it goes in `CLAUDE.md` § "File shape pointers" so future sessions can find it without grep.
- **Step-by-step "how to set up X"** — those go in `README.md` or `GETTING_STARTED.md`. Docs are for *why* and *what*, not *how*.
- **Recent changes / changelog** — `git log` is the changelog. Don't duplicate.
- **TODOs and bug lists** — these belong in GitHub Issues, not docs. Docs are stable; issue trackers are churn.
- **Personal notes / scratch work** — keep these in a personal scratch file, gitignored. Docs are for the team (even if the team is just you-now and you-six-months-from-now).

---

## The big picture

The doc system has one purpose: **make any session reproducible.** A new Claude Code session, opened cold, with these docs in context, should be able to pick up exactly where the last session left off — same understanding of the product, same understanding of the architecture, same understanding of what's deferred and why.

If a doc isn't pulling its weight on that goal, fix it or delete it. Don't keep documentation alive out of habit.

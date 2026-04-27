# AWU Product Starter

Starter template for building a standalone product with Claude Code, using the AutomateWithUs working conventions.

This is the **product** variant of the AWU starter — for when you're building a single, self-contained app rather than an "engine" in a multi-engine suite. Use this if you're learning the agentic-coding workflow, prototyping a side project, or shipping a v1 of something new.

If you're spinning up a new AWU engine (Bookings, Communications, etc.), use `awu_engine_starter` instead.

---

## What this template gives you

A small, opinionated set of files designed to make every Claude Code session productive from the first message:

- **`.claude/`** — slash commands and Claude permission settings, ready to use the moment you open the project.
- **`docs/`** — empty doc skeletons that `/discovery` populates: vision, positioning, decisions, deferrals, roadmap, UX principles.
- **`CLAUDE.md`** — the always-loaded working agreement: branching pattern, slice ceremony, code conventions, UX principles in summary.
- **`GETTING_STARTED.md`** — the 5-minute walk from "cloned the repo" to "running `/discovery`."
- **`.secrets.example`** — placeholder for any tokens you'll need (none required to start).

---

## The philosophy in 60 seconds

This template is built around three ideas:

1. **One Claude Code session per discrete unit of work.** A new feature, a discovery, a deploy — each gets its own session. Long sessions accumulate noise; short focused ones produce better thinking.
2. **Docs are the memory.** Vision, decisions, and deferrals live in `docs/` so any session can pick up cold. Code comments rot; structured docs don't.
3. **Per-slice ceremony.** Every feature slice ends the same way: verify, update docs, commit, PR. The `/ship` command runs it. Skipping the ceremony costs you context the next session you open.

If you've used Claude Code for one-shot prompts and walked away, this template is the next step: a workflow that makes it productive across days, weeks, and (eventually) collaborators.

---

## Quickstart

```bash
# 1. Clone or download this template into a new directory
git clone <this template> my-new-product
cd my-new-product

# 2. Open Claude Code in the project
claude

# 3. In Claude Code, run:
/setup

# 4. After /setup finishes (start a fresh session):
/discovery
```

Detailed walkthrough in `GETTING_STARTED.md`.

---

## What this template does NOT include (by design)

- **A frontend framework.** `/discovery` decides whether you need Next.js, plain React, a static site, a CLI, etc. — picking the stack before you understand the product is premature.
- **A database.** Local-only with git history is a fine starting point. Add SQLite, Supabase, or Postgres when the product actually needs persistence beyond a single dev machine.
- **Authentication.** Most learning projects can ship single-user-mode in v1. Auth gets added when the product needs it.
- **Hosting / deployment.** Local-only is fine until you have something worth showing. Adding Vercel / Netlify / Render is its own learning curve — don't stack it on top of learning the agentic workflow.

The template's job is to give you the **conventions and the doc system** so that when you do add those things, they land in a project that's already organized for them.

---

## File map

```
.
├── CLAUDE.md                  # always-loaded working agreement
├── README.md                  # this file
├── GETTING_STARTED.md         # detailed setup walkthrough
├── .gitignore
├── .secrets.example           # template for .secrets (gitignored)
├── .claude/
│   ├── settings.json          # Claude Code permission settings
│   └── commands/
│       ├── setup.md           # /setup — first-time prereqs
│       ├── discovery.md       # /discovery — vision conversation
│       ├── handoff.md         # /handoff — session close
│       └── ship.md            # /ship — slice close-out
└── docs/
    ├── DOC_GUIDE.md           # what each doc is for
    ├── NORTH_STAR.md          # the full vision (populated by /discovery)
    ├── PRODUCT.md             # positioning, ICP, distribution
    ├── ROADMAP.md             # tier-by-tier checklist
    ├── DECISIONS.md           # append-only architecture log
    ├── DEFERRALS.md           # what we explicitly didn't build
    ├── HANDOFF.md             # current state, kickoff for next session
    └── UX_PRINCIPLES.md       # the four UX rules
```

---

## Where this template came from

Distilled from the working patterns of [Duet](https://duetpay.io), an AutomateWithUs production product. The slash commands, doc system, and slice ceremony are the same patterns Duet uses in production — adapted here for solo learners and standalone products.

If you find something that should change in this template, tell Drew.

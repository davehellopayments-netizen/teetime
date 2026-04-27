# {{PRODUCT_NAME}} — Roadmap

> Empty template. `/discovery` will populate this. Mirrors the tier structure from `docs/NORTH_STAR.md`. This is the single source of progress — what's done, what's next, what's deferred. For the *why* behind each tier, see NORTH_STAR. For deferred-item rationale see `docs/DEFERRALS.md`.

Legend: `[x]` done · `[~]` in progress · `[ ]` not started

Last updated: **{{DATE}}**

**Next up:** {{NEXT_SLICE — typically "F00 — Tier 0 bootstrap" right after discovery}}

---

## Tier 0 — Foundation

Bootstrap: pick the stack, get "hello world" running, wire up the dev loop.

- [ ] {{e.g. Next.js scaffold + Tailwind}}
- [ ] {{e.g. dev server runs at localhost:3000 with hot reload}}
- [ ] {{e.g. confirm the verification commands in CLAUDE.md run clean}}
- [ ] {{e.g. first deploy to hosting (if applicable)}}

**Tier 0 milestone:** I can run the project locally and edit code that hot-reloads.

---

## Tier 1 — {{TIER_1_NAME}}

{{TIER_1_DESCRIPTION}}

- [ ] {{FEATURE_1}}
- [ ] {{FEATURE_2}}
- [ ] {{FEATURE_3}}

**Tier 1 milestone:** {{MILESTONE — e.g. "I can complete the core flow end-to-end on localhost"}}

---

## Tier 2 — {{TIER_2_NAME}}

{{TIER_2_DESCRIPTION}}

- [ ] {{FEATURE}}

---

## Tier 3+ — future tiers

{{FILL_IN_FROM_NORTH_STAR}}

---

## Infra decisions in place

(Populated as decisions are made. After `/discovery`, this should reflect the stack + branching + hosting choices.)

- **Branching:** feature → staging → main. Never PR straight to main. Cut feature branch off staging before the first edit.
- **Hosting:** {{e.g. "local-only for now" / "Vercel auto-deploys on merge to staging and main"}}
- **Stack:** {{e.g. "Next.js + TypeScript + Tailwind"}}
- **Data:** {{e.g. "in-memory / SQLite / Supabase / Postgres on Neon"}}
- **External services:** {{LIST}}

---

*This document mirrors the ceiling defined in `docs/NORTH_STAR.md`.*

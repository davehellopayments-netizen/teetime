# {{PRODUCT_NAME}} — North Star

> Empty template. `/discovery` will populate this. The structure below is a guide — feel free to expand sections as discovery surfaces detail.

## {{ONE_LINE_VISION}}

{{GUIDING_PRINCIPLES}}

- Ship tier by tier. Don't build Tier 3 before Tier 1 has at least one real user.
- {{ADD_OR_REPLACE}}

Last updated: **{{DATE}}**

---

## Tier 0 — Foundation

Bootstrap the project: pick the stack, get "hello world" running locally, set up the dev loop. No product logic.

| Item | Status | Notes |
|------|--------|-------|
| {{e.g. Next.js scaffold}} | `[ ]` | |
| {{e.g. local dev server runs}} | `[ ]` | |

**Milestone:** I can run `npm run dev` (or equivalent), see a page, and edit code that hot-reloads.

---

## Tier 1 — {{TIER_1_NAME}}

The MVP. {{TIER_1_PITCH}}

| Feature | Status | Notes |
|---------|--------|-------|
| {{FEATURE}} | `[ ]` | {{NOTES}} |

**Milestone:** {{TIER_1_MILESTONE — e.g. "I can book a tee time end-to-end on localhost"}}

---

## Tier 2 — {{TIER_2_NAME}}

{{TIER_2_DESCRIPTION}}

| Feature | Dependencies | Notes |
|---------|-------------|-------|
| {{FEATURE}} | {{DEPS}} | {{NOTES}} |

---

## Tier 3+ — future tiers

{{FILL_IN_TIERS_AS_DESIGN_EMERGES}}

Each tier should have:
- A one-line vision
- A feature table
- Data-model additions (if any)
- A milestone / success metric

---

## What's explicitly OUT OF SCOPE

The temptation list — capabilities that came up in discovery but don't belong in *this* product.

| Capability | Why not |
|-----------|--------|
| {{OUT_OF_SCOPE_1}} | {{REASON}} |

---

## Data evolution map

How the data model grows tier by tier. Migrations (or schema changes) are additive — no breaking changes.

```
Tier 1 (current):
  {{TABLES_OR_FILES}}

Tier 2:
  + {{NEW_TABLES_OR_FILES}}
```

---

## Success metrics

How we know each tier is working:

| Tier | Metric | Target |
|------|--------|--------|
| 1 | {{METRIC}} | {{TARGET}} |

---

*This document defines the ceiling, not the deadline.*

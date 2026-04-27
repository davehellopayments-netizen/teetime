# Architectural decisions

Append-only. Date the entry, summarize the decision, note the trigger to revisit.

Format per entry:

```markdown
## YYYY-MM-DD — Short decision title

**Decision.** What we decided.

**Why.** Why this shape, not the alternatives considered.

**Revisit when.** The signal that would prompt re-opening this decision.
```

Entries are additive — when a decision is superseded, write a new entry and link back to the old one rather than editing the original.

---

## YYYY-MM-DD — Example: {{Decision title}}

**Decision.** Replace with real decision.

**Why.** Replace with rationale.

**Revisit when.** Replace with trigger.

---

## What goes here vs. elsewhere

- **Decisions** = "we chose A over B, and here's why" (this doc)
- **Deferrals** = "we deliberately didn't do X yet" (`DEFERRALS.md`)
- **Roadmap** = "what's done, what's next" (`ROADMAP.md`)
- **Conventions** = "how we always do things" (`CLAUDE.md`)

If a future contributor (or future-you) would be confused by *why* the code is shaped a certain way, the explanation belongs here — not in a code comment. Code comments rot; decision entries don't.

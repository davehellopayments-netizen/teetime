# Deferrals

Running log of features, schema decisions, and integrations we've explicitly deferred. Each entry records why, the trigger that should prompt a revisit, and where it fits in the roadmap. Keeps scope contained in the short term without losing context for later.

Format:
- **Item** — what
- **Context** — what prompted considering it
- **Reason to defer** — why now isn't the time
- **Trigger to revisit** — the signal to prioritize
- **Roadmap home** — tier / slice it belongs to
- **Date deferred**

---

## {{CATEGORY_1 — e.g. "Auth and accounts"}}

### {{DEFERRED_ITEM_1}}
- **Context:** {{what prompted this}}
- **Reason to defer:** {{why now isn't the time}}
- **Trigger to revisit:** {{the signal — be specific. "When a user asks for it" is weak; "When we onboard a second user" is concrete.}}
- **Roadmap home:** {{tier}}
- **Date deferred:** {{YYYY-MM-DD}}

---

## How to use this doc

- **When scoping a feature:** scan the "Trigger to revisit" lines to see if anything has fired
- **When a user asks for a feature you didn't build:** look here to understand the prior reasoning
- **When closing a deferral:** move the entry to a closed section with resolution notes rather than deleting, so the history's preserved
- **When opening a new deferral:** add an entry at the bottom of the relevant section. Be specific about the trigger.

The point of this doc isn't to be a wishlist. It's to capture the *thinking* you did when you said no, so future-you doesn't have to re-derive it.

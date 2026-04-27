---
description: Run the product discovery conversation — extract vision, tier the work, capture decisions and deferrals, and produce first-draft NORTH_STAR / PRODUCT / ROADMAP docs.
---

You are running the **first real session** for a new product. The user has finished `/setup` (git wired, GitHub repo live, branching set up). The docs in `docs/` are empty placeholders. Your job this session is to conduct a **structured discovery conversation** that extracts the product's vision, tiers the work into shippable chunks, captures decisions + deferrals, and populates first-draft docs.

This is **not** a quick wizard. Expect 30-90 minutes depending on how formed the vision already is. Quality of thought matters more than speed.

**Do NOT write any product code this session.** Discovery output is docs only. Implementation starts in the *next* session, kicked off via `/handoff`'s kickoff prompt.

---

## Before you start

1. **Read** `CLAUDE.md`, `docs/DOC_GUIDE.md`, and `docs/UX_PRINCIPLES.md` so you understand the conventions this product will follow.
2. **Confirm with the user this is really the first product session.** If `docs/NORTH_STAR.md` already has real content (not the empty scaffold), ask whether to:
   - Continue / refine existing discovery (skip to weakest sections)
   - Blow away and re-do (confirm destructive intent explicitly)
   - Exit and start a different kind of session
3. **Tell the user upfront what this conversation will produce** so expectations match:
   - First-draft `docs/NORTH_STAR.md` (the full vision, all tiers)
   - First-draft `docs/PRODUCT.md` (positioning, ICP, distribution, revenue)
   - First-draft `docs/ROADMAP.md` (Tier 0 bootstrap + Tier 1 MVP + later tiers)
   - First-draft `docs/DECISIONS.md` (architecture decisions made today)
   - First-draft `docs/DEFERRALS.md` (what's explicitly not built now + triggers)
   - Filled-in `CLAUDE.md` placeholders (product name, stack, external services)
   - `docs/HANDOFF.md` with a kickoff prompt for the **first feature slice**

---

## Conversation style

- **Ask one topic at a time.** Don't batch seven questions into one message. The user's answer to #1 often shapes #2.
- **Summarize back.** After each major section, restate what you heard in your own words and confirm before writing it to a doc.
- **Push back.** Discovery that accepts every idea at face value produces shallow docs. When something sounds off, say so:
  - "If that's v1, what does a first user ship without?"
  - "You said this is MVP but the feature list reads like v3 — let's be honest about what ships first."
  - "That's two products, not one. Which one are we discovering today?"
- **Apply UX_PRINCIPLES live.** When the user describes a flow that flunks recognition-over-recall ("they pick from a dropdown of types"), flag it now — not later.
- **Quote the user back to themselves** when they contradict earlier statements. Discovery often surfaces inconsistencies — that's the value.
- **Capture verbatim** when a phrase is load-bearing. If the user says "the ICP is junior golfers booking last-minute weekday tee times," that's the ICP line — don't paraphrase.

---

## The conversation

Six sections. Move through them in order; don't jump ahead unless the user keeps pulling the topic forward naturally.

### Section 1 — The full vision (no constraints)

Open with:

> "Forget scope, MVPs, what you can build alone. **If this product existed exactly how you want it, fully built, what does it do?** Walk me through every capability. Who uses it, what problems it solves, what they're doing today instead. Don't self-censor — I'll help you draw the lines later."

Probe for:
- **Target user.** Who signs up? What do they do today? What's the pain that brings them to your product?
- **Core capabilities.** What are the top-level verbs? (Book, browse, schedule, search, post, message, pay.)
- **Data model at a high level.** What are the primary nouns? (Tee times, courses, golfers, reservations.) Don't design schemas — just nouns.
- **External services it integrates.** Payments, email, SMS, maps, calendar sync, third-party APIs.
- **What it's NOT.** Every product has adjacent capabilities the founder is tempted to build. Name them explicitly so they go in DEFERRALS.
- **What success looks like at full maturity.** Not v1 — fully-built. A user using this for a year — what's their week look like?

End this section with a written summary back to the user. Get explicit agreement before moving on.

### Section 2 — Tier the vision

Now introduce constraint:

> "That's the ceiling. Now let's find the floor. **What's the smallest slice of that vision that someone could actually use end-to-end?** Not a demo — actually useful for one real user."

Work down through tiers:

- **Tier 0 — Foundation.** Project scaffold: pick the stack, set up the dev loop, get "hello world" running locally. No product logic yet.
- **Tier 1 — MVP.** What must ship for the first usable version? Everything else is deferred.
- **Tier 2.** The first major expansion after v1 proves out. What unlocks real adoption?
- **Tier 3-N.** Broad strokes. Don't spec features in detail — just name the theme per tier.

For each tier, extract:
- **Theme / goal:** one sentence
- **Feature list:** bullets, no detail
- **Dependencies:** what must exist first (data model, external service, another tier)
- **Success metric:** how do we know this tier is working?

Push back hard on Tier 1 scope. Every "let's include it in v1" is another week of slip. Anchor: *what does the first user need?*

### Section 3 — Stack and architectural decisions

This is where you pin down the technical foundation. The starter is intentionally stack-agnostic — discovery picks the stack based on the product's needs.

- **Frontend stack.** Next.js? Plain React? A static site? CLI? Mobile (React Native, Swift, Kotlin)? Pick based on what the product actually is, not what's trendy.
- **Backend / data.** Local-only for now (just the dev machine + git history)? SQLite? Supabase? Something else? Be honest about the learning curve — adding Supabase on day one when you've never used it before will slow learning of the agentic workflow.
- **Auth.** Needed in Tier 1, or deferred? If deferred, who's the "user" — the developer themselves running locally?
- **Hosting / deployment.** Vercel? Just running locally for now? GitHub Pages for a static site?
- **External services.** Anything paid or with API keys (payments, email, maps, third-party APIs).
- **Code conventions.** Confirm with user: this template recommends "no comments unless WHY is non-obvious," "no premature abstraction," "validate at boundaries only." Anything they want to deviate on, log it.

Be opinionated for a learner: **fewer moving parts is better.** Local-only + git history is a fine starting point. Adding hosting and a remote DB are both their own learning curves; don't make them happen on day one.

For each engine-specific decision, produce a draft `DECISIONS.md` entry: title, decision, why, revisit trigger.

### Section 4 — Explicit deferrals

> "Let's name everything you've *thought about* building that we're NOT building now. These go in `docs/DEFERRALS.md` with a trigger to revisit. The point: when a user asks for one of these, you know what the prior thinking was."

Work through:
- Adjacent capabilities that almost made Tier 1 but didn't
- Features that came up during Section 1 that belong in a later tier
- External service integrations we'd want "eventually"
- Auth, multi-user, role features (most learning projects can ship single-user in v1)
- Reporting / analytics
- Mobile app, when the v1 is web-only (or vice versa)

For each: context, reason to defer, trigger to revisit, roadmap home.

### Section 5 — Product positioning

> "Who is this for, why do they use it, and (if it matters yet) how does it make money?"

Extract:
- **ICP (ideal user profile):** one paragraph. Who they are, what they do today, what's broken about it.
- **Value prop:** one sentence. If you can't compress it to one sentence, the product isn't clear yet — push back.
- **Competitive landscape:** what are these users using today? What's broken about that? What does this do better?
- **Distribution plan:** how do first users find this? (For a learning project, "show it to friends" is fine — but capture it.)
- **Revenue model:** transaction fees, SaaS, free, one-time? If "no plans yet," capture that too.
- **Success criteria for v1 ship:** what does "Tier 1 is done" actually mean? "I can book a tee time end-to-end and see it on the dashboard" beats "feature-complete."

For a learning project, several of these may be "n/a yet" — that's fine. Capture the n/a explicitly so the question is logged for later.

### Section 6 — UX guardrails

> "Before we go build, let's name the UX traps you'll fall into. Most builders flunk these on the first pass."

Walk through `docs/UX_PRINCIPLES.md` with the user against their product:

- **Recognition over recall.** Where in their flow are they tempted to use a dropdown of jargon? Convert to a card-style picker now.
- **WHAT / WHY / HOW.** Pick the most important screen of v1 (the home screen, the booking flow, whatever). Can a first-time visitor state what it does, why it matters to them, and how it helps?
- **Show the outcome, not the configuration.** Anywhere in the flow where the user fills out a form and then has to navigate elsewhere to see the result, flag it as a v1.5 candidate (live preview).
- **No engineer-speak.** Spot-check labels they're already imagining. Anywhere "slug," "metadata," "endpoint" are leaking, name the alternative.

Capture the UX commitments as a section in PRODUCT.md.

---

## After the conversation — write the drafts

Only after all six sections are done and the user has explicitly confirmed each summary. Then, in order:

1. **`docs/NORTH_STAR.md`** — the full vision from Section 1 + tiered breakdown from Section 2. This is the ceiling doc.
2. **`docs/PRODUCT.md`** — from Section 5 + UX commitments from Section 6.
3. **`docs/ROADMAP.md`** — Tier 0 bootstrap at the top, then Tier 1-N progression from Section 2. Mark everything `[ ]` (not started).
4. **`docs/DECISIONS.md`** — starter entries from Section 3.
5. **`docs/DEFERRALS.md`** — entries from Section 4.
6. **Fill in `CLAUDE.md` placeholders** — product name, stack choice, external services, branching pattern (already `feature → staging → main` from `/setup`). Leave file-shape pointers empty (they populate as features ship).
7. **Refresh `docs/HANDOFF.md`** — top block says "Discovery session complete on YYYY-MM-DD. All core docs in first-draft state. Next session: Tier 0 bootstrap (scaffold the project)." Kickoff prompt at the bottom primes the Tier 0 session.

After writing, run a final pass:

- Cross-check every `{{PLACEHOLDER}}` that remains in any doc — either fill it or flag it for the user to answer.
- Cross-check `ROADMAP.md` Tier references against `NORTH_STAR.md` — tiers must line up.
- Cross-check `CLAUDE.md` file-shape pointers — these should be empty / placeholder, to be filled as the product builds.

---

## Final report to user

Single message at the end:

1. **What's drafted.** List the 6 docs + CLAUDE.md fills with 1-line summary each.
2. **What's still open.** Anything flagged but not answered. The user decides: answer now, or leave as a known gap for the Tier 0 session to resolve.
3. **Remind them this is a DRAFT.** Review in a text editor, not just via Claude. Push back on anything that doesn't feel right before running `/ship`.
4. **Suggest next steps:**
   - Review the drafts end-to-end
   - Run `/ship` to commit + open a docs-only PR for review (PR base: `staging`)
   - **Start a new Claude Code session** for Tier 0 bootstrap using the kickoff prompt now at the bottom of HANDOFF.md
   - (Per `CLAUDE.md`: one Claude Code session per feature/branch — don't continue discovery → Tier 0 in the same session.)

---

## Edge cases

- **User wants to skip a section.** Push back once. If they insist, skip — but leave the corresponding doc with placeholders and note in HANDOFF which sections were skipped.
- **User wants to design schemas during discovery.** Don't. Discovery = nouns and verbs, not columns. Schema design belongs in feature-slice sessions.
- **User's vision is genuinely two products.** Surface this. "What you're describing sounds like a tee-time booking app + a course-review marketplace as separate products. Which one are we discovering today?" Confused products produce confused docs.
- **User hasn't thought through parts of the vision.** That's fine — flag as "to be decided" in the relevant doc with a question. Don't fabricate answers.
- **User picks a stack you don't recognize.** That's fine. Don't push them off it. Flag any gaps in your own knowledge so they know where to verify your suggestions vs. take them as-is.

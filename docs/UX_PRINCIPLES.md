# UX Principles

Backend correctness is necessary but not sufficient — if a user can't figure out how to use the product, the architectural wins don't matter. This doc is the canonical reference for the UX lens applied to every product decision.

These principles travel with this template. Adopt them; don't water them down.

---

## Who you're designing for

You don't know yet — that's what `/discovery` Section 5 figures out. But the principle holds across every audience: **a user should be able to use a feature without ever having to ask "what does this word mean?"**

If your product's users are domain experts in *their* field but not technologists (small business owners, hobbyists, end consumers), the bar is even higher. They will close the tab if a screen makes them feel stupid, and they won't come back.

---

## The four rules

### 1. Recognition over recall

The moment a UI asks a user to *know the name of a thing to pick it*, you've outsourced UX work to them.

**Bad.** A dropdown labeled "Booking type" with options `tee`, `lesson`, `range`. The user has to know what each name means before they can choose.

**Good.** A card-style selector showing each option as a card with:
- A short, plain-English title ("Reserve a tee time", "Book a lesson", "Hit at the range")
- A 1-line description of when to use it
- A thumbnail or sketch of what they'll see

The user thinks "oh, that's the kind of thing I want" without ever needing to know what you call it internally.

**Where this applies.** Anywhere you offer a choice: page types, plan tiers, payment methods, recurring vs. one-time options, anything multi-option.

### 2. WHAT / WHY / HOW

Every form, modal, and empty state should answer three questions at the level the user cares about:

- **WHAT** is this screen / feature / object?
- **WHY** is it relevant to me?
- **HOW** does it help me do what I came here to do?

You don't need three labeled sections. Usually a sentence at the top of the screen + well-named labels + a one-line explainer below the title is enough. The test: if you read only what's on screen, can you state all three in your own words? If not, the screen isn't ready.

**Bad.** A "New Tee Time" form that opens directly to a `course_id` input with no context.

**Good.** A "Book a Tee Time" intro that says *what* it does ("Reserve a tee time at one of your favorite courses"), *why* it matters ("Most weekend slots fill 48 hours in advance — book ahead to lock in a time"), and *how* it helps ("Pick a course, pick a window, we'll show you available times to confirm").

### 3. Show the outcome, not the configuration

A user filling out a form should be looking at a live preview of the thing they're building. Don't make them mentally model "field X drives display Y" — show it changing in real time.

The Stripe Checkout customizer does this well: drag the accent color, see the button change. Drag the logo, see it appear. The configuration form and the rendered output share the screen.

**Where this applies.**
- Profile / account creation (live preview of the public profile)
- Booking flows (live preview of the confirmation card before payment)
- Any branding / customization screens

It's often a v2+ build, but worth flagging up front so you don't lock in form layouts that assume "fill out the whole thing → save → navigate elsewhere to see it." That mental model gets harder to retrofit.

### 4. No engineer-speak in user-facing copy

Backend concepts that have leaked or could leak into labels, helper text, error messages, button text, page titles:

| Engineer-speak | User-facing alternative |
|---|---|
| `slug` | "Link address" — or render the URL preview live and label the field "Choose your link" |
| `recurrence` / `cadence` | "How often?" with options like Daily, Weekly, Monthly |
| `idempotent` | Never user-facing. Rephrase: "Safe to retry — duplicate clicks won't double-book." |
| `webhook` | Internal. If exposed in settings, "automated notification" or specific named events |
| `metadata` | Internal. If user-facing, name the thing it stores ("Notes", "Custom fields") |
| `cron` / `schedule` | "Automatic" or specific timing ("runs every morning at 9 AM") |
| `endpoint` / `API key` | Only in developer-facing surfaces. If a user is reading this, you've leaked. |
| `id` / `uuid` | Either hide or render as a friendly identifier. Never make users type these. |

When proposing a label or copy string, ask: *would my mom understand this on first read?* Or, more concretely: *would a 55-year-old golf course manager who's never used a SaaS app before understand this on first read?*

---

## Process

These rules apply **during design conversations, not as a polish pass at the end.** A type-picker that flunks recognition-over-recall is a blocker to settle before building, the same way a missing schema column or a broken API contract would be.

Flag UX violations early. The cost of pausing to settle a copy choice or a picker shape before implementation is low; the cost of retrofitting a form once the data model is locked in is high.

When proposing a new screen, form, type-picker, or copy change, surface any of:

- A choice where the user must know terminology to pick the right option
- Copy that doesn't make WHAT/WHY/HOW clear in one read
- Forms with no live preview of the outcome
- Engineer-speak leaking into labels, helper text, or error messages
- A form that requires the user to navigate elsewhere to see the result of their changes

---

## Why this matters

It's tempting, especially when you're learning, to ship the working backend and call it "done." Most failed SaaS products have working backends. The reason they fail is users couldn't figure them out.

If you ship beautiful architecture with clumsy UX, you've built the same product that didn't work. That's the failure mode to avoid.

---

## Related docs

- `CLAUDE.md` § "UX principles" — tight version loaded into context every session
- `docs/PRODUCT.md` § "UX commitments" — your product's specific application of these principles
- `docs/NORTH_STAR.md` — the full feature vision
- `docs/DECISIONS.md` — architectural decisions; UX implications often surface here

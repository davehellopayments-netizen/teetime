# Getting Started

A walk from "I downloaded this template" to "I'm running `/discovery` on a fresh project." Plan for ~15 minutes.

If you've never used Claude Code before, do **Phase 0** first. If you have, skip to **Phase 1**.

---

## Phase 0 — Install the prerequisites (one-time, ever)

Skip if you already have these.

### Claude Code

The CLI you'll use to run sessions.

```bash
# macOS / Linux
curl -fsSL https://claude.ai/install.sh | bash

# Or follow the official install guide:
# https://docs.claude.com/en/docs/claude-code/quickstart
```

Verify:

```bash
claude --version
```

### GitHub CLI (`gh`)

You'll use this to create the GitHub repo and open PRs without leaving the terminal.

```bash
# macOS
brew install gh

# Other OSes: https://github.com/cli/cli#installation
```

Verify:

```bash
gh --version
```

### Git identity

Set your name and email if you haven't already.

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

### Optional: Node.js

Only required if your product will use a JavaScript / TypeScript stack (Next.js, plain React, etc.). `/discovery` will help you decide. If you already have it via `nvm`, `volta`, or a system install, you're set.

```bash
node --version  # should print v20+ ideally
```

---

## Phase 1 — Set up your new project

### 1. Get the template into a new directory

Two options:

**Option A — Clone the template** (if it's a git repo somewhere you can access):

```bash
git clone <template repo URL> my-new-product
cd my-new-product
rm -rf .git  # start fresh; we'll re-init in /setup
```

**Option B — Copy the directory directly** (if you have local access):

```bash
cp -r /path/to/awu_product_starter my-new-product
cd my-new-product
rm -rf .git  # if any
```

The point is: you want a fresh directory containing the template files, with no git history yet.

### 2. Open Claude Code

```bash
claude
```

Claude Code launches an interactive session anchored to your current directory.

### 3. Verify the slash commands are available

In the Claude prompt, type `/` and you should see:

- `/setup`
- `/discovery`
- `/handoff`
- `/ship`

If they don't appear, the `.claude/commands/` directory wasn't picked up — make sure you're in the project root and try restarting `claude`.

### 4. Run `/setup`

Type:

```
/setup
```

Claude will walk you through:

- Verifying your environment (Claude Code, gh, git, optionally Node)
- Confirming git identity
- Authing with GitHub (`gh auth login`)
- `git init` (if not already a repo)
- Creating the GitHub repo via `gh repo create`
- Setting up `feature → staging → main` branching
- Creating the `.secrets` file from `.secrets.example`
- First commit + push

Take it one step at a time. If something fails, Claude will help you debug it before moving on.

When `/setup` finishes, your project is wired: GitHub repo live, branches created, first commit pushed, `.secrets` ready (empty for now).

### 5. Close the session

Per the rule **"one Claude Code session per discrete unit of work,"** close this session before moving to discovery.

```
/exit
```

---

## Phase 2 — Run `/discovery`

### 6. Open a fresh Claude Code session

```bash
claude
```

### 7. Run `/discovery`

```
/discovery
```

This is a 30-90 minute structured conversation. Claude will walk you through:

- The full vision (no constraints)
- Tiering the work (Tier 0 bootstrap, Tier 1 MVP, Tier 2+ expansion)
- Stack and architectural decisions (Next.js? SQLite? local-only? deployed?)
- Explicit deferrals (what you're choosing NOT to build now)
- Product positioning (ICP, distribution, revenue)
- UX guardrails for your specific product

Output: first-draft versions of every doc in `docs/`. **No code this session.**

### 8. Review the drafts

Open the docs in your editor (VS Code, Cursor, whatever). Read them end-to-end. Push back on anything that doesn't feel right — these become the foundation everything else builds on.

### 9. `/ship` the discovery docs

```
/ship
```

This commits the doc updates and opens a PR (`feature/discovery → staging`). Merge when you're satisfied.

---

## Phase 3 — Start building

### 10. Open another fresh session

```bash
claude
```

### 11. Paste the kickoff prompt

The kickoff prompt for the **Tier 0 bootstrap** session is at the bottom of `docs/HANDOFF.md` (`/discovery` wrote it for you). Paste it as your first message.

Tier 0 is: scaffold the project, get "hello world" running, confirm the verification commands run clean, (optionally) deploy.

### 12. Repeat for every feature slice

For every feature slice from then on:

1. Open a new Claude Code session
2. Paste the kickoff prompt from HANDOFF.md
3. Cut a feature branch off staging: `git fetch origin staging && git checkout -b feature/fNN-name origin/staging`
4. Build the feature
5. Run `/handoff` (refreshes HANDOFF.md, generates kickoff prompt for next session)
6. Run `/ship` (verify, update docs, commit, PR)
7. Close the session, open a new one for the next slice

That loop is the entire workflow.

---

## When you're ready to add more

The template intentionally starts small. As your product grows, you'll likely add:

- **Hosting** (Vercel, Netlify, Render) — when you want to share your project publicly
- **A database** (SQLite for local, Supabase / Neon / Postgres for hosted) — when you need data to persist beyond your dev machine
- **Authentication** (Clerk, Auth0, NextAuth, Supabase Auth) — when you have a second user
- **External APIs** (Stripe for payments, Resend for email, Twilio for SMS, etc.) — as features need them

Each of these is its own learning curve. Don't stack them all on day one. The template's job is to give you a **place to land them** — `docs/DECISIONS.md` for the choices, `docs/DEFERRALS.md` for what you're putting off, `CLAUDE.md` § "External services" for the operational details — so the project stays organized as it grows.

---

## Troubleshooting

### Slash commands don't show up

Make sure you're in the project root (where `.claude/` lives). Restart `claude`. If still missing, check `ls .claude/commands/` to confirm the files are there.

### `gh auth login` fails to open a browser

Use the token-paste flow. Generate a token at https://github.com/settings/tokens with `repo` scope, then `gh auth login` and choose "Paste an authentication token."

### `git push` says "no upstream"

You probably skipped Step 5 of `/setup`. Run `git remote -v` to check; if there's no `origin`, run `gh repo create <name> --private --source=. --remote=origin` (or `--public`).

### `/setup` errors midway

It's safe to re-run. Skip the steps that already succeeded.

### I want to use this template for my next project too

Make a copy of this directory before you start filling in the placeholders. Or, even better, fork the template repo so you can pull updates as the conventions evolve.

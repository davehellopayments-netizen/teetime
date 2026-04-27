---
description: First-time setup wizard. Verifies Claude Code prerequisites, GitHub auth, git identity, repo wiring, then prepares the project for /discovery.
---

You are running the **very first command** in a brand-new project from the AWU product starter. The user just cloned (or downloaded) the template and opened a Claude Code session in it. Nothing else has happened yet.

Your job is to walk the user through the prerequisites that make every other workflow in this template work. Don't skip ahead. Don't write product code. Don't run `/discovery` yourself — that's the next session.

This command is **safe to re-run** if a step needs revisiting. It won't overwrite anything that's already configured.

---

## Conversation style

- **One step at a time.** Confirm each step succeeded before moving to the next.
- **Show, don't assume.** Run the check command, paste the actual output, then decide.
- **Explain the why** for any step the user might find unfamiliar — they're learning the agentic-coding workflow, not just clicking through a checklist.
- **Don't store secrets in chat.** When the user pastes a token, immediately move it to `.secrets` and confirm `.secrets` is gitignored before continuing.

---

## Step 1 — Verify the environment

Run these in parallel, paste the output back:

```bash
claude --version
gh --version
git --version
node --version
```

Expected:
- `claude` — present (Claude Code CLI). If missing, point the user at https://docs.claude.com/en/docs/claude-code/quickstart
- `gh` — present (GitHub CLI). If missing, suggest `brew install gh` (macOS) or the equivalent for their OS.
- `git` — any modern version is fine.
- `node` — only required if they plan to build a Node/Next/React app. If they're using Python or another stack, skip the node check and move on.

If anything is missing, stop and ask the user to install it. Don't try to install on their behalf — let them choose the install path.

---

## Step 2 — Confirm git identity

```bash
git config --get user.name
git config --get user.email
```

If either is empty or wrong (e.g. defaults to a personal email when this is a work project), help them set it:

```bash
git config --global user.name "Their Name"
git config --global user.email "their@email.com"
```

Use `--local` (without `--global`) if they want this identity scoped to this one repo. Ask which they prefer if it's ambiguous.

---

## Step 3 — Confirm GitHub auth

```bash
gh auth status
```

If not authenticated, walk them through:

```bash
gh auth login
```

Choose **GitHub.com** → **HTTPS** → **Login with a web browser**. The browser flow is friendlier than the token paste.

After auth, re-check `gh auth status` and confirm the account they logged in as is the right one (especially if they have multiple GitHub accounts).

---

## Step 4 — Initialize the git repo

Check whether this directory is already a git repo:

```bash
git status
```

If it errors with "not a git repository", initialize:

```bash
git init -b main
```

Use `main` as the default branch (modern convention; matches what every hosted git provider uses by default).

If the user has a strong opinion about their default branch name, defer to them.

---

## Step 5 — Create the GitHub remote

Ask the user for a repo name (default: the local directory name) and visibility (public / private).

Create it via `gh`:

```bash
gh repo create <name> --<public|private> --source=. --remote=origin
```

This creates the repo on GitHub AND wires the local `origin` remote in one shot. Confirm with:

```bash
git remote -v
```

If the user already has a remote configured (they cloned the template via `git clone`), don't overwrite it — ask whether to keep the existing remote or change it.

---

## Step 6 — Create the `.secrets` file

The template ships `.secrets.example` and `.gitignore` already includes `.secrets`. Verify that:

```bash
cat .gitignore | grep secrets
```

Then copy the example:

```bash
cp .secrets.example .secrets
```

Open `.secrets` (don't `cat` it back to chat — it's about to hold real values). The user will fill in tokens as they need them. For Step 1 (just learning), no tokens are required yet.

If they want to add a GitHub PAT (Personal Access Token) for use in CI or scripts later, point them at https://github.com/settings/tokens and tell them to paste the value into `.secrets` directly — never into chat.

---

## Step 7 — Set up the branching pattern

This template uses `feature → staging → main` from day 1, even for solo learners. Build the muscle memory now and you won't have to retrain it later when you join a team.

Create the `staging` branch:

```bash
git checkout -b staging
git push -u origin staging
git checkout main
```

Now `main` is production-truth and `staging` is the integration branch. Every feature branch will cut off `staging`, get PR'd into `staging`, and then a separate `staging → main` PR promotes it.

---

## Step 8 — First commit

Stage the template files and commit. Use a HEREDOC so the formatting stays clean:

```bash
git add .
git commit -m "$(cat <<'EOF'
chore: initial commit from awu_product_starter

Bootstrap docs, CLAUDE.md, .claude/ commands, and the empty
docs/ scaffolding. Discovery session next.

Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>
EOF
)"
git push -u origin main
```

Confirm the push succeeded and the GitHub repo now shows the files.

---

## Step 9 — Sanity-check the slash commands

Tell the user to type `/` in their Claude Code prompt. They should see:

- `/setup` (this command)
- `/discovery`
- `/handoff`
- `/ship`

If any are missing, the `.claude/commands/` directory may not have been picked up. Have them restart the Claude Code session.

---

## Final report to the user

Single short message:

1. **What's done.** Bullet list of everything that succeeded (env verified, git identity set, GitHub auth, remote created, branches set up, first commit pushed).
2. **What's still optional.** Things they didn't need yet (Vercel CLI, Supabase, deployment automation) — note that these come later when they're ready to deploy.
3. **What's next.** Tell them: **start a new Claude Code session and run `/discovery`**. Don't run `/discovery` in the same session as `/setup` — the rule throughout this workflow is one Claude Code session per discrete unit of work.
4. **The opening prompt for the discovery session.** Copy-paste-ready, something like:

   > Starting discovery for **{their product idea}**. I just finished `/setup` in the prior session. Read `CLAUDE.md`, `docs/DOC_GUIDE.md`, and `docs/UX_PRINCIPLES.md`, then run `/discovery`.

---

## Edge cases

- **User is on Windows / WSL.** All commands should still work. If `gh auth login` fails to open a browser, suggest the token-paste flow as the fallback.
- **User cloned (not initialized fresh).** Skip Step 4 (`git init`) but check the remote points at *their* repo, not the template upstream.
- **User has `gh` authed to the wrong account.** `gh auth switch` lets them pick. If they don't have the right account added, `gh auth login` again with the new account.
- **User wants to skip `staging` and just use `main`.** Push back once — explain the muscle-memory argument. If they insist, document the choice in `docs/DECISIONS.md` so future-you knows why the branching is non-standard.
- **User asks about Vercel / Supabase / Clerk.** Tell them: those are layered in later when they're ready to deploy or add auth/data. The starter intentionally doesn't pre-configure them — `/discovery` will surface whether they're needed.

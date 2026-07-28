# CLAUDE.md

Guidance for Claude Code working in this repository.

## What this repository is

A project created from the **`claude-codespace-starter`** template. Right now it
contains the **Codespace setup** (Claude Code + bypass mode + Figma MCP + the
visual-feedback comment tool) and **no application code yet**. As you add real
code, document it in the **"This project" section at the bottom** (or run `/init`
to regenerate this file from the code) — but **keep the "System setup" sections**,
they describe how every Codespace for this repo is wired.

---

# System setup (true for every project from this template — keep these)

## How the Codespace bootstraps

Three config files work together:

- **`.devcontainer/devcontainer.json`** — on **create** it installs the `claude`
  CLI, clones the living visual-feedback tool to `/workspaces/visual-feedback`, and
  runs its `setup.sh`; on **start** it launches that tool's dev server on port 3000
  serving this project. It also installs the Claude Code VS Code extension, enables
  bypass permission mode, and passes `FIGMA_API_KEY` into the container.
- **`.claude/settings.json`** — `defaultMode: bypassPermissions` + a small allowlist.
- **`.mcp.json`** (CLI) and **`.vscode/mcp.json`** (VS Code) — the Figma MCP server,
  reading `${FIGMA_API_KEY}` from the env.

## The visual-feedback tool is a separate, *living* repo

It is **not** part of this project. It's cloned fresh into every Codespace at
**`/workspaces/visual-feedback`** (from `github.com/demetrearges206/claude-visual-feedback`),
because a GitHub template copies its contents once and detaches — anything embedded
would freeze. **To improve the tool for all projects, edit its clone and push:**

```bash
cd /workspaces/visual-feedback     # the tool's own repo, a sibling of this project
# edit overlay.js / serve.js / dev.sh, test with: bash dev.sh "$PWD" 3000
git commit -am "..." && git push   # → updates the tool for every project
```

New Codespaces clone the latest automatically; existing ones update with
`git -C /workspaces/visual-feedback pull`. Editing *this* repo never changes the
tool, and vice-versa. Full model: that repo's `ARCHITECTURE.md`.

## Using it / reading feedback

- The comment server auto-starts on **port 3000** serving this project. Restart it
  with `bash /workspaces/visual-feedback/dev.sh "$PWD" 3000` (also forwards/publishes
  the port and prints a URL + QR).
- **Comment from a phone:** open the forwarded port URL with `?comment=1`, triple-tap
  → tap an element → send. (Port auto-publishes if the `VF_GH_PAT` secret is set;
  otherwise make it Public in the Ports panel.)
- **When the user says they sent feedback/a comment, read `.vf-comments.json`** in
  this project root — each entry has the exact CSS selector. Act on them; safe to
  delete after.

## Account-level setup (one-time per repo, can't live in the repo)

- **`FIGMA_API_KEY`** and **`VF_GH_PAT`** are **Codespaces secrets** (Settings →
  Codespaces → Secrets). Personal Codespaces secrets are **"Selected repositories"
  only** — there is *no* "All repositories" option — so each new repo must be added
  to the list. A secret only injects when a Codespace **starts**, so grant access
  before/at first launch (then Stop + Start once if you grant it after booting).
- **Grant in one step (future-proof):** run
  **`bash /workspaces/visual-feedback/grant-secrets.sh`** — it grants *this* repo
  access to **every** Codespaces secret you have, so new secrets are picked up
  automatically. It needs your account login, so run it from a Codespace where
  you've done `gh auth login` (e.g. your main one); a brand-new repo's Codespace
  can't grant itself (its tokens aren't privileged on first boot).
- **Claude login:** authenticate on first `claude` run.

## Workflow preferences

- **Commit & push every change.** Don't leave files uncommitted — after any edit,
  commit and push without being asked. Only pause to confirm no secret/token is in a
  file before it goes public.

---

# This project (not filled in yet)

**At the start of a session, if this section is still empty, offer to run `/onboard`**
— a quick, plain-language setup interview (anyone can answer it) that fills this in.
For a richer pass once the project is more defined, suggest **`/onboard-deep`**. Once
there's real code, `/init` can also regenerate this from the code.

**Also at session start, check whether this repo's Codespace secrets are wired up:**
if `VF_GH_PAT` is missing from the environment (a cheap local check —
`[ -n "$VF_GH_PAT" ] && echo present || echo missing`; never print the value), this
repo hasn't been granted your Codespaces secrets yet, so the comment-tool port won't
auto-publish and Figma MCP is off. Remind the user once and point them at the fix in
**"Account-level setup"** above: run `bash /workspaces/visual-feedback/grant-secrets.sh`
from a logged-in Codespace (or their main one), then Stop + Start this Codespace. Don't
nag every turn — mention it once per session.

This section should end up covering, in plain terms:

- **What it is & who it's for.**
- **Current goal** — the first thing to get done here.
- **Always / Never** — anything to consistently do or avoid.
- **(once there's code) Run / build / test** — the exact commands.

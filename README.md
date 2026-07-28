# Claude Codespace Starter

A template repository that gives every new project a Codespace pre-wired with
**Claude Code**, **bypass permission mode**, and the **Figma MCP** — no manual
setup per project.

## How to use it

1. On GitHub, click **Use this template → Create a new repository**.
2. Open the new repo in a **Codespace** (Code → Codespaces → Create codespace).
3. Wait for the container to build. When it finishes you'll have:
   - the `claude` CLI installed and on PATH,
   - the Claude Code VS Code extension installed,
   - permission mode defaulting to `bypassPermissions` (no prompts),
   - the Figma MCP server wired up (project scope).
4. Replace `CLAUDE.md` with notes for your actual project (or run `/init`).

## One-time account setup (do this once, ever)

Two things can't live in the repo for security reasons — set them once at the
**account** level and they flow into every Codespace you create afterward:

### 1. Figma API token (only if you use Figma)

GitHub → **Settings → Codespaces → Secrets** → New secret:

- **Name:** `FIGMA_API_KEY`
- **Value:** your Figma personal access token
- **Repository access:** click **Select repositories** and check each repo that
  should have Figma access.

> Must be a **Codespaces** secret, not an Actions secret — Actions secrets are
> invisible inside a Codespace.

> **Per-repo, not "all repos".** Personal-account Codespaces secrets only let you
> grant access to repositories that *already exist* — there is no "All
> repositories" option. So **each time you create a new project from this
> template, return to this secret and add the new repo to the list.** One extra
> click per project; it's GitHub's security model, not something a file can
> automate.

### 2. Claude login

The first time you run `claude` (or open the extension) in a fresh Codespace,
authenticate with your Anthropic account when prompted.

## What's in here

| Path | Purpose |
|------|---------|
| `.devcontainer/devcontainer.json` | Installs the Claude CLI + extension, sets bypass mode, passes `FIGMA_API_KEY` into the container, **clones the visual-feedback tool**, and auto-starts its comment server on port 3000 |
| `.claude/settings.json` | Default bypass permission mode + a small git/serve allowlist |
| `.mcp.json` | Figma MCP server (CLI / project scope) |
| `.vscode/settings.json` | Tells the VS Code extension to launch in bypass mode |
| `.vscode/mcp.json` | VS Code-native Figma MCP server |
| `CLAUDE.md` | Per-project instruction file template — **replace this per project** |

## Visual-feedback comment tool (a *living* dependency)

The devcontainer clones **[claude-visual-feedback](https://github.com/demetrearges206/claude-visual-feedback)**
(a separate public repo) into `/workspaces/visual-feedback` on every Codespace and
auto-starts its comment server. Open `…?comment=1`, triple-tap, tap an element, send
— Claude reads the structured feedback.

**It's deliberately NOT copied into this template.** A GitHub template copies its
contents once and detaches, so anything inside it would freeze. The tool lives in
its own repo and is **cloned fresh** each Codespace — that's what keeps it living.

**To update the tool for ALL projects:** edit it in its clone and push:
```bash
cd /workspaces/visual-feedback     # the tool's own repo, sibling to your project
# ...edit, test with: bash dev.sh...
git commit -am "..." && git push   # → updates claude-visual-feedback (the single source of truth)
```
New Codespaces clone the latest automatically; existing ones get it with
`git -C /workspaces/visual-feedback pull`. (Updating *this template* only affects
*future* projects.) See the tool's `ARCHITECTURE.md` for the full model.

## Removing Figma

If a project doesn't use Figma, delete `.mcp.json` and `.vscode/mcp.json`. The
`FIGMA_API_KEY` env passthrough in the devcontainer is harmless if unused.

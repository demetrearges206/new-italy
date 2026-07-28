# Starting a new project — step by step

A beginner-friendly walkthrough for spinning up a new project from this template
with Claude, bypass mode, Figma, and the visual-feedback comment tool all ready.

---

## Phase A — Create the new repo from this template

1. In your browser, go to the template:
   **https://github.com/demetrearges206/claude-codespace-starter**
2. Click the green **`Use this template`** button (top-right) → **`Create a new repository`**.
3. Fill in:
   - **Owner:** your account (`demetrearges206`)
   - **Repository name:** your project name, e.g. `my-new-app`
   - **Private** or **Public:** your choice (Private is fine)
4. Click **`Create repository`**.

You now have a brand-new repo that's a copy of the template.

---

## Phase B — (Only if you'll use Figma) give the new repo the secret

The Figma token is an account-level secret; each repo must be granted access.

1. Top-right avatar → **`Settings`**.
2. Left sidebar → **`Codespaces`**.
3. Under **Secrets**, find **`FIGMA_API_KEY`** → click **Edit** (pencil).
4. Under **Repository access**, open **`Select repositories`**, check your **new repo**.
5. Click **`Save changes`**.

Skip this whole phase if the project doesn't use Figma.

---

## Phase C — Open the Codespace

1. Go to your new repo's main page.
2. Click the green **`<> Code`** button → **`Codespaces`** tab → **`Create codespace on main`**.
3. Wait ~1–2 minutes while it builds. Behind the scenes it:
   - installs the Claude CLI + extension and turns on bypass mode,
   - clones the **visual-feedback** tool to `/workspaces/visual-feedback`,
   - installs its dependencies,
   - auto-starts the comment server on **port 3000**.

When it opens, you're in VS Code (in the browser or desktop).

---

## Phase D — First time inside the Codespace

1. **Sign in to Claude:** open the Claude Code panel (or run `claude` in the
   terminal). The first time, authenticate with your Anthropic account when asked.
   (Bypass mode means no per-action permission prompts.)
2. **Approve Figma MCP** (if used): the first time, approve the `figma` server when
   prompted; check with `/mcp`.
3. **Make it your project:** replace `CLAUDE.md` with notes for *this* project, or
   ask Claude to run `/init`. Add your actual project files.

---

## Phase E — Comment on your app from your phone

1. Open the **Ports** panel (tab next to the Terminal).
2. Find port **3000**. To open it on your phone, right-click → **Port Visibility →
   Public** (set it back to Private when done).
3. Open the forwarded URL on your phone, adding **`?comment=1`**, e.g.
   `https://<your-codespace>-3000.app.github.dev/<page>?comment=1`
   (or ask Claude to print a QR code with `bash /workspaces/visual-feedback/dev.sh`).
4. **Triple-tap** the page → the comment tools appear → tap an element → type a
   note → send. Claude reads the structured feedback.

---

## Handy to know

- **"URL stopped working" / phone asks to download the page** = the port reverted
  to Private. Re-set it Public (Phase E step 2) or run `dev.sh`.
- **Resume after restarting the Codespace:** `bash /workspaces/visual-feedback/dev.sh`
  restarts the server, forwards/publishes the port, and prints the URL + QR.
- **Improve the comment tool for ALL your projects:** edit it in its clone and push —
  `cd /workspaces/visual-feedback`, change something, `git commit -am "…" && git push`.
  See `ARCHITECTURE.md` in that repo.

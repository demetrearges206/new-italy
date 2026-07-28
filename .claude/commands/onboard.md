Run a quick, friendly setup interview to fill in this repo's `CLAUDE.md` "This
project" section. **Assume the person may be non-technical** — keep it plain,
short, and skippable. The goal is *just enough* context to be useful, not a
complete spec.

## How to run it

1. Say hi briefly: you'll ask ~4 quick questions, all optional, and they can add
   as much or as little detail as they want. "I don't know yet" is always fine.

2. Ask these, in plain language (no jargon like "stack", "build", "CI"). Use the
   **AskUserQuestion** tool for the multiple-choice one; ask the open ones in chat,
   one at a time:

   a. **"In a sentence or two — what is this project?"** (open)
      If the answer is vague (e.g. "a website"), drill down **once**, gently:
      *"Got it — who's it for, and what should it do or produce for them?"* One
      follow-up only; don't interrogate.

   b. **"What kind of project is this?"** (multiple choice):
      *Brand / style guide / content* · *Website or web app* · *A tool or utility*
      · *Something else*

   c. **"What's the first thing you want to get done here?"** (open) — the
      immediate goal.

   d. **"Anything I should always keep in mind, or always avoid?"** (open, optional)
      Offer examples so it's easy to answer: *e.g. "keep the tone warm and simple,"
      or "never use stock-photo clichés," or "always mobile-first."* Capture as an
      **Always / Never** line.

3. Keep it light. Never block on an answer; skips are fine.

4. **Write it into `CLAUDE.md`:** replace the "This project (fill in as you build)"
   section with what you learned, **in their words — specific, not generic.** Cover:
   what it is & who it's for, the current goal, and an **Always / Never** line if
   they gave one. **Leave every "System setup" section above it untouched.**

5. **Commit and push** (this repo's preference is commit-and-push every change).

6. Close by letting them know: they can rerun `/onboard` anytime, and once the
   project is more defined they can run **`/onboard-deep`** for a richer interview
   (problem, audience, success, voice, what's out of scope).

## Principles (from how good context guides are written)
- **Interview, don't hand them blanks.** Ask; don't make them fill placeholders.
- **Specific over generic.** "Recipe cards for a CPG launch" beats "a website."
- **One gentle drill-down** on vague answers, then move on.
- **Plain language, optional throughout.** Anyone should be able to answer.

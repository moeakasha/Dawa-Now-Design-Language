# Dawa Now — Design Brain · Agent Instructions

> **Stop. Read this before you open Figma or draw anything.**
> This repo is the single source of context for designing Dawa Now. Any agent (Claude, Cursor, Copilot, Gemini…) working alongside the Figma MCP must load these files first, design second, and write back what it learned last.

Scope: **UX/UI only** — behaviour, design language, patterns, UI element specs and Figma conventions.
Maturity: **Foundation level.** There are **no design tokens yet.** Values in these files are *observed values* from the current Figma screens, not tokens. Do not invent tokens, variables or styles unless a designer asks.

---

## 1. Mandatory read order

Read **all** of these, in order, before any design task. They are short on purpose.

| # | File | Why you need it |
|---|---|---|
| 1 | [`brain/00-product-context.md`](brain/00-product-context.md) | What Dawa Now is, who it serves, the five core needs |
| 2 | [`brain/01-experience-principles.md`](brain/01-experience-principles.md) | The rules every decision is judged against |
| 3 | [`brain/02-design-language.md`](brain/02-design-language.md) | Voice, tone, copy rules, visual language |
| 4 | [`brain/03-behaviours.md`](brain/03-behaviours.md) | How screens and controls behave |
| 5 | [`brain/04-patterns.md`](brain/04-patterns.md) | Reusable screen patterns and when to use each |
| 6 | [`brain/05-ui-elements.md`](brain/05-ui-elements.md) | Element-by-element specifications |
| 7 | [`brain/06-figma-specifications.md`](brain/06-figma-specifications.md) | File map, naming, canvas rules, MCP gotchas |
| 8 | [`brain/07-flows.md`](brain/07-flows.md) | Product map, flows and screen inventory with node IDs |
| 9 | [`brain/08-decision-log.md`](brain/08-decision-log.md) | Why things are the way they are |
| 10 | [`brain/09-open-questions.md`](brain/09-open-questions.md) | What is **not** decided — never silently decide these |
| 11 | [`brain/10-learning-log.md`](brain/10-learning-log.md) | What designers corrected — the living memory |
| 12 | [`brain/11-illustration-style.md`](brain/11-illustration-style.md) | Where illustration is used, its style and subject library |

If a task touches only one area, you still read 00–02 and 10. The learning log is where past mistakes live; skipping it repeats them.

---

## 2. Before you design

1. **Load the brain** (section 1).
2. **Inspect the live file.** Use the Figma MCP to read the current state of the relevant screens (file and node IDs are in `06` and `07`). The design keeps moving — the canvas may be newer than these docs.
3. **Resolve conflicts this way:**
   - Figma differs from the docs → **Figma wins** (a designer changed it). Note the difference in `10-learning-log.md`.
   - Request conflicts with a principle → follow the request, say which principle it bends, and log it.
   - The task needs an answer listed in `09-open-questions.md` → ask, or design the most reasonable option **and flag it**. Never present an open question as settled.
4. **State your plan in one or two lines**, then start. Designers here prefer to see a first design and refine it, not approve plans.

## 3. While you design (non-negotiable rules)

- **New work goes in a new Section.** Never overwrite a designer's screens. Design first, the designer refines.
- **Screens only on the canvas.** No sticky notes, step labels, arrows, headers or captions. Section names and frame names carry the meaning. Explanations go in this repo.
- **Keep what's already there.** When copying or rebuilding a designer's section, keep existing annotations and the handoff layout — frame positions, gaps and spacing are deliberate.
- **Fonts:** Codec Pro is primary but is **local-only** — the Figma MCP cannot load it. When Codec Pro can't be applied, use **Outfit** (same weight) without asking. See `06` §Fonts.
- **Copy follows `02-design-language.md`.** Task-led titles, sentence case, key nouns capitalised, benefit in the subtitle.
- **Reuse before you create.** Clone existing elements (status bar, back button, progress, buttons, fade) from current screens rather than drawing new ones.
- **One task per screen.** If you add a field, ask whether it earns its place (see principle P2).

## 4. After you design — write back (this is how the brain grows)

The designer will refine your output. That refinement is the most valuable signal in this repo.

1. When a designer shares a refined version, **diff it against what you produced** (copy, layout, hierarchy, element choice, flow).
2. Append an entry to [`brain/10-learning-log.md`](brain/10-learning-log.md) using the template there: *what I did → what the designer did → the lesson → the rule it changes.*
3. If the lesson changes a rule, **update the owning file** (`02`–`07`) and add a dated entry to [`brain/08-decision-log.md`](brain/08-decision-log.md) explaining *why*.
4. If you added screens, update the inventory in [`brain/07-flows.md`](brain/07-flows.md) with node IDs.
5. New illustrations → record them in `brain/11-illustration-style.md` §2.
6. New uncertainty → add it to [`brain/09-open-questions.md`](brain/09-open-questions.md).

Rules for editing the brain:
- **Append, don't erase.** Superseded rules get struck through with a pointer to the decision that replaced them.
- Every rule should carry its **why**. A rule without a reason will be broken by the next agent.
- Keep files scannable: tables and short bullets over prose.
- Changes to principles (`01`) need a designer's explicit approval.

---

## 5. Quick reference card

| Thing | Current value |
|---|---|
| Product | Dawa Now — online pharmacy (Sudan) |
| Figma file | `Pharma-App` · key `T0uBMAKGyg4A39ISbzV0fA` |
| Source-of-truth page | `Design Language` (id `75:369`) |
| Frame | 375 × 812 (iPhone X/11 Pro class) |
| Side margin | 16 (screens) · 24 (welcome + map CTAs) |
| Primary type | Codec Pro (fallback Outfit) |
| Title / subtitle | Bold 28/34 · Regular 15/22 `#6E7171` |
| Primary button | 343 × 52, radius 26, fill `#111111`, label Bold 16 white |
| Brand green | `#004133` (also `#003A2C` in welcome gradients) |
| Verification channel | WhatsApp OTP, country code +249 |

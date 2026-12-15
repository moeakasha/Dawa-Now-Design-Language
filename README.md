# Dawa Now · Design Brain

The shared UX/UI memory for **Dawa Now**, an online pharmacy app for Sudan.
It records how the product behaves, how it speaks, which patterns it uses, how every element is specified, and **why** each decision was made, so designers and AI agents start from the same context.

> Foundation stage: there are no design tokens yet. Values here are observed from the current Figma screens.

## What's inside

```
AGENTS.md                      ← agents read this first (read order, rules, write-back protocol)
CLAUDE.md                      ← Claude Code entry point (imports AGENTS.md)
brain/
  00-product-context.md        what the product is and who it serves
  01-experience-principles.md  the rules decisions are judged against
  02-design-language.md        voice, tone, copy rules, visual language
  03-behaviours.md             how screens and controls behave
  04-patterns.md               reusable screen patterns
  05-ui-elements.md            element specifications
  06-figma-specifications.md   file map, naming, canvas rules, MCP notes
  07-flows.md                  product map, flows, screen inventory (node IDs)
  08-decision-log.md           dated decisions and their reasons
  09-open-questions.md         what is not decided yet
  10-learning-log.md           designer corrections: the growing library
  11-illustration-style.md     illustration role, style, subjects and specs
```

## Use it with an agent + Figma MCP

1. Clone the repo into your workspace:
   ```bash
   gh repo clone moeakasha/Dawa-Now-Design-Language
   # or
   git clone https://github.com/moeakasha/Dawa-Now-Design-Language.git
   ```
   Pull often (`git pull`): the brain grows as the design evolves.
2. Connect the **Figma MCP** in your agent (Claude Code, Cursor, VS Code…), signed in to an account that can open the `Pharma-App` file.
3. Open the repo as the project folder. Claude Code picks up `CLAUDE.md` automatically. Other agents: point them at `AGENTS.md`, or start with *"Read AGENTS.md and follow it."*
4. Ask for design work as usual. The agent loads the brain, checks the live Figma file, designs in a new Section, then writes what it learned back here.

## Use it as a designer

- Read `01`, `02` and `04` before you touch the file. They're the fastest way in.
- If you change a rule in Figma, record it: a line in `10-learning-log.md`, and a dated entry in `08-decision-log.md` if it's a real decision.
- Got a question that isn't settled? Add it to `09-open-questions.md` instead of deciding it on the canvas.

## Install Codec Pro

The primary typeface, Codec Pro, is local to each designer's machine. Without it, Figma substitutes. Agents working through the Figma MCP can't load it and use **Outfit** instead (see `brain/06-figma-specifications.md`).

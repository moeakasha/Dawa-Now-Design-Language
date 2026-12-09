# 10 · Learning Log

**The growing library.** Every time a designer refines an agent's output (or changes the canvas), the lesson goes here, so no agent repeats the mistake.

Agents: read this every time. Append new entries at the **top**. Promote recurring lessons into the owning spec file (`02`–`07`) and the decision log.

## Template

```
### L-NNN · YYYY-MM-DD · short title
- **Agent did:** …
- **Designer did:** …
- **Lesson:** …
- **Rule changed:** file § section (or "none — one-off")
- **Screens:** node IDs
```

---

## UI lessons: agent onboarding draft (`36:178`, 5 screens) vs designer's refined section (`75:505`)

### L-026 · 2026-11-30 · Keep Spoon's base chrome
- **Designer did:** kept the round back button, the small centred step progress and the white fade behind the bottom button.
- **Lesson:** these are settled. Reuse them; don't redesign them.
- **Rule changed:** `05` §Navigation, §Buttons.

### L-025 · 2026-11-30 · Spot illustrations, not icons, on intro screens
- **Designer did:** 3D/flat spot illustrations (pin, bell, pills, WhatsApp) above intro titles.
- **Rule changed:** `11` (new file), `04` PT-04.

### L-024 · 2026-11-30 · Show the channel
- **Designer did:** added a WhatsApp notification banner on the verification screen.
- **Lesson:** show where the code arrives. It builds trust and cuts confusion (P5).
- **Rule changed:** `03` §B5, `05` §Containers.
- **Screens:** `75:715`

### L-023 · 2026-11-30 · Two button sizes for two contexts
- **Designer did:** 343 × 52 (radius 26, label 16) on form screens; full-pill 327 wide (label 18) on full-screen map views and in sheets.
- **Rule changed:** `05` §Buttons.

### L-022 · 2026-11-30 · Primary buttons are ink, not green
- **Agent did:** brand-green primary buttons.
- **Designer did:** ink `#111111`. Green stays for progress, the active code box and links.
- **Rule changed:** `02` §Colour roles, D-007, Q-06.

### L-021 · 2026-11-30 · Address details in a bottom sheet over the map
- **Agent did:** a full-page address form.
- **Designer did:** a bottom sheet over the map. A "Save as" field was added, City and Area are prefilled, sheet fields use radius 8.
- **Rule changed:** `04` PT-07, `03` §B6.
- **Screens:** `75:619`

### L-020 · 2026-11-30 · The confirm button waits for the pin
- **Designer did:** designed the empty map (Confirm disabled) and the pinned map (enabled) as separate screens.
- **Lesson:** design states explicitly. Disabled until valid.
- **Rule changed:** `03` §B6, `05` §Buttons (disabled).
- **Screens:** `75:561`, `75:590`

### L-019 · 2026-11-30 · Location is map-first, not a form
- **Agent did:** a mint "Use my current location" button plus City / Area / Landmark fields.
- **Designer did:** a full map with a pill search bar, a pin inside a delivery radius and a round current-location button.
- **Rule changed:** `04` PT-06.

### L-018 · 2026-11-30 · Legal line on the first screen, above the button
- **Designer did:** placed the privacy/terms line on the Name step, just above *Continue*.
- **Rule changed:** `04` PT-02, `05` §Text blocks.
- **Screens:** `75:506`

### L-017 · 2026-11-30 · Intro screens are centred; form steps are left-aligned
- **Designer did:** intro screens use a centred illustration, a 30/36 title and a centred subtitle. Form steps keep a left-aligned 28/34 title.
- **Rule changed:** `04` PT-02 vs PT-04, `05` §Text blocks.

### L-016 · 2026-11-30 · The defer option is a text button stacked above the primary
- **Designer did:** a vertical stack anchored at the bottom: the text button (*Maybe later* / *Skip for now* / *Not now*), 12 gap, then the primary.
- **Lesson:** not an outline button, not a link elsewhere on the screen.
- **Rule changed:** `05` §Buttons (text button), `04` PT-04.

### L-015 · 2026-11-30 · End on the last ask, not a success screen
- **Agent did:** an "You're all set, Mohammed!" confirmation screen.
- **Designer did:** removed it. The flow ends on the notifications ask.
- **Lesson:** don't add celebration screens that delay the user reaching medicine (P1).
- **Rule changed:** `07` §3.

### L-014 · 2026-11-30 · Name comes first, alone
- **Agent did:** one "Tell us about you" screen with name, National ID, ID photo and insurance.
- **Designer did:** name as a light first step. ID and insurance aren't in onboarding for now.
- **Lesson:** start with the easiest, warmest question. Keep heavy identity data out of the first-run flow.
- **Rule changed:** `07` §3, Q-04.

### L-013 · 2026-11-30 · A priming screen before every ask
- **Agent did:** went straight into the mobile-number form.
- **Designer did:** added an intro screen first (illustration, task title, benefit, defer), as with location and notifications.
- **Lesson:** every optional or sensitive ask gets a PT-04 priming screen first.
- **Rule changed:** `04` PT-04, `03` §B3, `01` P8.
- **Screens:** `75:673`

---

## Copy & process lessons

### L-012 · 2026-11-30 · Use the emoji in saved-place labels
- **Agent did:** Save as → "Home".
- **Designer did:** "🏡 Home".
- **Lesson:** small warmth is welcome in user-owned labels.
- **Rule changed:** `02` §Microcopy (emoji allowed sparingly, never in titles or buttons).
- **Screens:** `75:619`

### L-011 · 2026-11-30 · Codec Pro comes back after an agent edit
- **Agent did:** switched headlines to Outfit to edit them through the MCP.
- **Designer did:** restored Codec Pro on several screens locally.
- **Lesson:** Outfit is a working fallback, not a replacement. Codec Pro stays primary in the file.
- **Rule changed:** `06` §Fonts.

### L-010 · 2026-11-30 · The number is mobile AND WhatsApp
- **Agent did:** "Enter your WhatsApp number".
- **Designer did:** "Add your mobile & WhatsApp Number" / "Enter your Mobile WhatsApp number".
- **Lesson:** don't treat it as WhatsApp-only. It's the user's main number, which also receives WhatsApp.
- **Rule changed:** `03` §B5.
- **Screens:** `75:673`, `75:694`
- **Still open:** the button and field label still say "Add mobile number" / "WhatsApp number"; make them consistent.

### L-009 · 2026-11-30 · A question screen must be a question
- **Agent did:** turned "regular medicines / chronic condition" into a task: "Add your Regular Medicines", *Add my medicines* / *I don't take any*.
- **Designer did:** asked for a real question → "Do you take Regular Medicines?" with *Yes, I do* / *No, I don't*.
- **Lesson:** when the intent is a decision, keep it a question and make the buttons answers. The task-led rule applies to tasks, not decisions.
- **Rule changed:** `02` §Titles (rule 2), `01` P9, `04` PT-05.
- **Screens:** `75:754`

### L-008 · 2026-11-30 · Capitalise key nouns in titles
- **Designer did:** "Delivery Location", "WhatsApp Number", "Regular Medicines".
- **Lesson:** key nouns are capitalised for emphasis inside sentence-case titles.
- **Rule changed:** `02` §Titles (rule 3).

### L-007 · 2026-11-30 · Titles name the task; benefits go in the subtitle
- **Agent did:** "Get order updates on WhatsApp", "Where should we deliver, Mohammed?"
- **Designer did:** "Add your mobile & WhatsApp Number", "Add your Delivery Location, Mohammed".
- **Lesson:** lead with what the user does (a verb). The benefit lives in the subtitle.
- **Rule changed:** `02` §Titles (rule 1), `01` P4.
- **Screens:** `75:673`, `75:529`

### L-006 · 2026-11-30 · Don't take over the designer's machine
- **Agent did:** used computer use to type into Figma because the MCP couldn't load Codec Pro.
- **Designer did:** stopped it: "Use MCP."
- **Lesson:** stay within the Figma MCP. Use the Outfit fallback or ask.
- **Rule changed:** `06` §Working through the MCP.

### L-005 · 2026-11-30 · The designer refines in place; respect the layout
- **Agent did:** built a clean 5-screen onboarding.
- **Designer did:** rebuilt and expanded it (WhatsApp intro, map flow, bottom sheet) with deliberate frame spacing.
- **Lesson:** an agent's first pass is a draft. Keep the designer's structure, spacing and annotations when iterating.
- **Rule changed:** `06` §Canvas rules (3).

### L-004 · 2026-11-30 · Sentence case beats all caps
- **Agent did:** wrote all-caps welcome headlines, matching the original.
- **Designer did:** asked to try "Aa" → sentence case was kept.
- **Rule changed:** `02` §Titles (rule 4), D-003.

### L-003 · 2026-11-30 · Strong statement + clear action
- **Designer feedback on welcome copy:** "the goal: very strong statement + clear actions". Prefers concrete, phone-anchored lines ("Find any medicine from your phone") over abstract ones.
- **Rule changed:** `02` §Voice, `04` PT-01.

### L-002 · 2026-11-30 · Check the font before editing
- **Lesson:** text in Codec Pro can't be edited through the MCP. Detect the font first and switch to Outfit if needed. Don't fail halfway through a batch.
- **Rule changed:** `06` §Fonts.

### L-001 · 2026-11-30 · Keep text consistent across mocks
- **Agent did:** caught that the OTP digits (4-8-2-9) didn't match the WhatsApp message (5739).
- **Lesson:** sample data has to be consistent across a flow: name, number, code, address.
- **Rule changed:** none (a habit). Sample data in use: Mohammed · +249 91 234 5678 · code 5739 · Khartoum / Al Riyadh.

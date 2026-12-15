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

### L-045 · 2026-12-15 · Frames that clip cut off text
- **Designer did:** flagged clipped glyphs ("CIF or account…").
- **Lesson:** Codec Pro on Auto line height draws outside its box; a clipping parent cuts it. Unclip every frame holding text; only screens clip.
- **Rule changed:** `02` §Line height, `06` §Working through the MCP.

### L-044 · 2026-12-15 · Title and caption collided
- **Designer did:** "I'm not happy with this type of spacing at all."
- **Lesson:** Auto line height + 1–2 px gap makes stacks clash. Use fixed line heights (BOK invoice scale); if Codec can't be edited, raise the gap to 6–7 px. The wallet invoice was replaced with a copy of the BOK invoice.
- **Rule changed:** `02` §Line height. **Screens:** `249:7725`, whole Onboarding page.

### L-043 · 2026-12-15 · Wallet icon is soft grey, like every row icon
- **Agent did:** used a green filled wallet circle in summary rows.
- **Designer did:** changed it to `#636363` 5% with a black glyph and asked to apply it across.
- **Rule changed:** D-024, `05` §List row.

### L-042 · 2026-12-15 · Success screens follow one benchmark
- **Designer did:** pointed at `249:6651` as the benchmark for every success screen.
- **Lesson:** rebuild from the benchmark, don't restyle a different layout. Outfit is wider than Codec, so long titles were shortened ("Paid with Wallet!", "Topped up, Mohammed!").
- **Rule changed:** `05` §Success screen, PT-09, D-022.

### L-041 · 2026-12-15 · Payment list = BOK payment card
- **Agent did:** aligned radius and padding only; the list kept dividers, tinted selected row, title-above-caption and badges.
- **Designer did:** "this is not right, fix it."
- **Lesson:** aligning means the **whole row anatomy** (caption above value, 32 icon, line under row, no tint, no badges), not just the container.
- **Rule changed:** `05` §List row, D-023. **Screens:** `249:7918` and copies.

### L-040 · 2026-12-15 · Corner smoothing 100%
- **Designer did:** set iOS smoothing on his frames and asked to apply it to the rest.
- **Rule changed:** `02` §Shape, D-021.

### L-039 · 2026-12-15 · Sheets drifted from the source of truth
- **Agent/earlier drafts did:** wallet sheets at x 8 / w 359 / radius 24, 36–40 px inputs, 46 × 54 OTP, 50 px buttons, 52–56% scrims, a ✕ on list sheets, sheets floating above the CTA.
- **Lesson:** copy BOK specs exactly (x 7, w 361, r 12, p 12, 48 fields, 48 × 56 OTP, 52 buttons, 65% scrim, bottom-anchored, no ✕).
- **Rule changed:** `05` §Checkout & payment, D-019, D-020.

### L-038 · 2026-12-15 · A failing MCP script rolls back everything
- **Agent did:** deleted old nodes before cloning a logo from them; the script failed and nothing applied.
- **Lesson:** clone first, delete last; take shared assets from the source-of-truth section.
- **Rule changed:** `06` §Working through the MCP.

### L-037 · 2026-12-10 · Money format, and payment modals stay ink
- **Designer did:** set prices as "3,900 <sub>SDG</sub>" (amount first, ~⅔-size suffix). In the Bankak modals, made *Send code* and *Pay* **black**, not Bankak red. Bankak red stays only on the checkout's "Pay with bankak" brand button. The failed sheet's secondary became an underlined link, "Choose different method". Added the Notifications sheet after Order placed.
- **Rule changed:** `02` §Money. `05` §Buttons: brand colour only on the brand-entry button; everything inside our modals uses ink.
- **Screens:** `219:14951`

### L-036 · 2026-12-10 · One back button, and a small top label instead of hero titles
- **Designer did:** replaced the map's arrow-only header with the standard round **Back** (36 px, `#F5F5F7`, at 16,63). Added a centred **15 Bold top label** at y 73 ("Delivery location", "Your Cart") instead of a 28 pt hero title that eats the screen.
- **Rule changed:** `05` §Navigation. Every step screen uses the same round Back and a centred 15 pt label. Hero titles stay only on illustrated intro/permission screens and the search landing. The subtitle moves up to y 120.
- **Screens:** section `191:13584` (01, 06, 07, 08, 09, 10, 11)

### L-035 · 2026-12-10 · Modals are illustration-led and decisive, not option lists
- **Agent did:** a prescription modal with a 22 pt left title, a list of option rows (Take a photo / Upload from gallery with chevrons), and a skip link with a caption.
- **Designer did:** a centred modal. The 3D illustration (144 px) on top, then a centred Bold 16 title and a Regular 12 grey subtitle, a 32 gap, then **one** black primary and **one** text action. Scrim at 65%. The skip state screen and the caption were removed.
- **Lesson:** don't re-create OS choices in our UI (camera vs gallery is the system picker's job). One decision per modal. Let the illustration carry the meaning. Smaller, calmer type inside modals. Stop "designing for the AI's completeness": every row, caption and state must earn its place, or it goes.
- **Rule changed:** `04` (new modal pattern), `05` §Containers, `01` P3.
- **Screens:** `197:1443`, `203:1485`, `203:1596`, `197:1536`

### L-034 · 2026-12-10 · Cart bar gets a bag icon; count and action at equal weight
- **Agent did:** cart bar with plain "2 items" text.
- **Designer did:** added an outline shopping-bag icon (white, ~1.1 stroke) before "2 items". Both "2 items" and "View cart" are Codec Pro Bold 15.
- **Lesson:** an icon makes the bar read as the cart at a glance, without adding words. The count and the action share one type size.
- **Rule changed:** `05` §Buttons (cart bar).
- **Screens:** `95:582`

### L-033 · 2026-12-10 · One primary per screen: steppers are outlined
- **Agent did:** filled black steppers next to a black cart bar and primary button, which made too many primaries.
- **Designer did:** outlined stepper: no fill, 1 px `#111111` stroke, black − qty +.
- **Rule changed:** `05` §Buttons. Steppers and add buttons are outlined. Only one filled black action per screen (the CTA or the cart bar).
- **Screens:** `139:815` and all steppers in `93:394`

### L-032 · 2026-12-09 · Glass pill nav with a separate Cart circle; profile back on top
- **Designer did:** shared a reference: a frosted glass pill of filled-icon tabs, with Cart as its own circle beside it. Asked for Profile back in the top bar.
- **Rule changed:** `05` §Navigation. Supersedes the 5-tab bar from L-031.
- **Screens:** `95:730`, `100:683`

### L-031 · 2026-12-09 · Keep the designer's priming illustrations; cart lives in the nav
- **Designer said:** keep the WhatsApp and location illustration screens. The cart belongs in the nav (not the top): Home · My orders · Cart · Consult · Profile.
- **Agent applied:** both intro screens are back in checkout without defer buttons, because the order needs them. A cart badge replaces the floating cart bar on tab screens, and Profile moved from the top bar into the nav.
- **Lesson:** an illustrated priming screen is part of the brand experience, so don't optimise it away. "Less is more" removes duplicates, not personality.
- **Rule changed:** `05` §Bottom tab bar, `04` PT-04.

### L-030 · 2026-12-09 · Simple tab bar over a floating pill
- **Agent did:** a floating dark pill nav with an expanding active tab.
- **Designer did:** pointed to Spoon's tab bar: full width, white with blur, outline icons with small labels, black active / grey inactive, and no orange plus.
- **Lesson:** navigation should be plain and predictable. Primary actions live in the content, not in the nav.
- **Rule changed:** `05` §Navigation (Bottom tab bar).
- **Screens:** `95:730`, `100:683`

### L-029 · 2026-12-09 · Less is more: remove anything without a purpose
- **Designer said:** "every single element that doesn't serve a purpose, remove it".
- **Agent applied:** removed the back button after sign-in, the extra suggestion chips, the cart subtitle that assumed a location, the duplicate prescription notice, the WhatsApp/location priming screens inside checkout (the cart already gives the reason) and the step progress on checkout steps.
- **Rule changed:** `01` (applies to P2, P3), `04` (priming screens optional when the context already explains the ask).

### L-028 · 2026-12-09 · No totals before delivery is chosen
- **Designer said:** don't show a total until the customer selects delivery.
- **Rule changed:** cart bar shows the item count only. Cart review has no subtotal. Totals appear after delivery options.

### L-027 · 2026-12-09 · Secondary round buttons are soft, not black
- **Designer said:** the scan button isn't primary, so make it less black, and use a scan icon.
- **Rule changed:** `05` §Buttons. Secondary icon buttons use a soft fill `#F2F2F5` with an ink icon. Black is for primary actions only.

### L-026b · 2026-12-09 · The whole first run is onboarding; ask for data when it's needed
- **Designer said:** link the mobile number and location into the whole experience and harmonise it.
- **Lesson:** don't front-load sign-up data. Ask for mobile and location at checkout, when delivery needs them. Google sign-in supplies the name, so the name step is dropped.
- **Rule changed:** `03` §B5, §B6, `07` §3.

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

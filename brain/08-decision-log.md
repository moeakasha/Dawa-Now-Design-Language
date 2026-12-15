# 08 · Decision Log

Every meaningful UX/UI decision, with its **why**. Newest first.
Format: `D-NNN · date · decision`, followed by context, why, and what it affects. Superseded decisions are struck through, never deleted.

---

### D-024 · 2026-12-15 · Row icons are soft grey; only brand logos keep colour
- **Decision:** 32 round icon, `#636363` 5% fill, black glyph — including the Dawa Now Wallet icon. Bankak/Fawry/Apple Pay etc. keep their brand image.
- **Why:** one quiet icon language; colour is reserved for brands and the single primary action. Designer set it on `249:7706`.

### D-023 · 2026-12-15 · No badges that every option carries
- **Decision:** removed "Instant" / "Fastest" tags from payment-app lists.
- **Why:** a label on every row tells nothing apart (less is more).

### D-022 · 2026-12-15 · One success-screen anatomy for every completion
- **Decision:** order placed (Bankak, cash, wallet) and wallet top-up all use benchmark `249:6651`: check mark, message, summary card of rows, primary + outlined secondary. *Download Invoice* is an in-card link, not a button.
- **Affects:** `249:7660`, `249:7816`, `249:7608`, `249:8534`.

### D-021 · 2026-12-15 · Corner smoothing 100% everywhere
- **Decision:** iOS-style smoothing on every rounded corner.

### D-020 · 2026-12-15 · Wallet journeys mirror the BOK checkout exactly
- **Decision:** wallet checkout and wallet top-up reuse BOK specs for sheets, fields, OTP, buttons, cards, rows, Back button and scrim (`05` §Checkout & payment).
- **Why:** the same payment moment must feel identical whichever method the customer picks.

### D-019 · 2026-12-15 · Checkout Bankak section `249:5483` is the single source of truth
- **Decision:** the designer's final BOK checkout defines payment UI. Any deviation elsewhere is a bug, not a variant.

### D-018 · 2026-12-10 · Prescription is asked for when adding to the cart, not at checkout
- **Decision:** tapping + on a *Require Prescription* item opens a modal: **Take a photo** · **Upload from gallery** · *Skip for now* ("Our pharmacist will ask for it before delivery"). After an upload, a preview appears, then *Add to cart*. The item tag turns green (*Prescription added*) or stays orange (*Prescription needed*) if skipped.
- **Why:** asking at checkout causes drop-off at the most expensive moment. Asking in context, with a skip, keeps the flow moving without blocking.
- **Affects:** `197:1443`, `197:1536`, `197:1616`, `197:1708`. Removes the prescription row from checkout.

### D-017 · 2026-12-10 · Checkout: one screen, changes in sheets, Bankak + cash
- **Decision:** a single checkout screen (delivery details, delivery speed, payment, prescription, total). Changing location or number opens a bottom sheet with saved items plus *Add new location* / *Add another number*. Payment is **Bankak (BOK)**, with a red Apple-Pay-style button, or **Cash on delivery**, with a black *Place order* button. The total appears for the first time here, once delivery is chosen.
- **Why:** Uber and HungerStation show everything on one scannable screen and keep edits in context. One filled action per screen. The pay method decides the button.

### D-016 · 2026-12-10 · Login help = “Can’t sign in? Get help” link + help card
- **Decision:** on the welcome story, help sits as a quiet text link under the sign-in button (“Can’t sign in? **Get help**”), with no header Support. Tapping it, or a failed sign-in, shows a card above the button: “Can’t sign in?”, a short reassurance, and two outlined actions: **Call hotline** and **WhatsApp us**.
- **Why:** help appears where the friction happens, in the thumb zone, without adding a second primary action. Hotline and WhatsApp cover the critical moment. Email was dropped as too slow.
- **Explored:** header pill, three-channel sheet, call button beside the CTA, urgent chip (section `146:719`).
- **Affects:** `143:5200`, `147:803`.

### D-015 · 2026-12-09 · No Next buttons on the welcome story; search comes first after sign-in
- **Decision:** the welcome story auto-plays with only *Continue with Google* and *Support*. After sign-in, the first landing is a quick medicine search with one-tap add and a − n + stepper, plus a floating cart bar. *Skip for now* leads to Home, which adapts (search banner, empty regular-medicines card). The cart persists on Home until checkout.
- **Why:** stakeholder input. Someone in an urgent situation is frustrated by tapping through slides. The product's job is getting medicine fast (P1).
- **Affects:** `93:394`. Supersedes the *Next → Get started* CTA sequence in `04` PT-01.

### D-014 · 2026-12-09 · Create the design brain repo
- **Decision:** UX/UI knowledge lives in versioned Markdown, one file per handoff topic, and agents read it before designing.
- **Why:** designers and agents need shared context. Designer corrections need to stick instead of repeating.

### D-013 · 2026-11-30 · Notifications priming follows the regular-medicines question
- **Why:** refill reminders are the strongest reason to allow notifications. Asking right after a "Yes, I take regular medicines" answer makes that reason concrete (P8).
- **Affects:** `75:754` → `75:545`.

### D-012 · 2026-11-30 · Ask about regular medicines / chronic conditions as a yes/no question
- **Decision:** "Do you take Regular Medicines?" with *Yes, I do* / *No, I don't*. The subtitle gives diabetes and blood pressure as examples.
- **Why:** one question covers both regular medication and chronic illness. Answer-style buttons capture "no" as data (P9).

### D-011 · 2026-11-30 · Address = map pin + landmark field, in a bottom sheet
- **Decision:** location intro → map (search, current location, pin in a radius) → bottom sheet with Save as / City / Area / Street & nearby landmark.
- **Why:** Sudanese addresses are landmark-based (P6). The sheet keeps the map context. City and Area are derived from the pin to cut typing.

### D-010 · 2026-11-30 · Verification via WhatsApp; one number for mobile and WhatsApp
- **Why:** WhatsApp is the primary channel; SMS is unreliable. The designer made clear the number is both the user's mobile and their WhatsApp (L-010).

### D-009 · 2026-11-30 · Copy rule: task-led titles, benefit in subtitles, key nouns capitalised
- **Why:** the designer's refinements consistently replaced benefit-led titles with direct tasks (L-007, L-008).

### D-008 · 2026-11-30 · Codec Pro → Outfit fallback in MCP work
- **Why:** Codec Pro is local-only and Figma's servers can't load it. Outfit is the closest available geometric sans.

### D-007 · 2026-11-30 · Primary buttons stay ink black (`#111111`)
- **Context:** an agent-built version used brand green buttons. The designer's refined version returned to black.
- **Why (inferred, to confirm):** black keeps actions neutral and lets green read as brand and progress accents. See `09`.

### D-006 · 2026-11-30 · Name is collected first, then used to personalise
- **Why:** a warm start. The first name makes later asks feel personal (P7).

### D-005 · 2026-11-30 · Defer options on every optional ask
- **Decision:** *Maybe later* (WhatsApp), *Skip for now* (location), *Not now* (notifications).
- **Why:** P1. Never block access to medicine with optional setup.

### D-004 · 2026-11-30 · Strip Spoon-inherited onboarding
- **Context:** the onboarding was copied from the designer's calorie-tracker app, Spoon: name, birth date, gender, goal, height, weight, speed, then plan setup.
- **Decision:** remove everything that doesn't serve the pharmacy requirements (`07` §2).
- **Why:** P2. Every question has to earn its place.

### D-003 · 2026-11-30 · Welcome headlines in sentence case, not all caps
- **Why:** all caps felt shouty and hurt readability over photography. Sentence case is friendlier and easier to read.

### D-002 · 2026-11-30 · Story progress shows position
- **Decision:** past segments are full, the current one is partly filled, later ones are empty.
- **Why:** before this, every welcome screen showed segment 1 as active, so users couldn't tell where they were.

### D-001 · 2026-11-30 · Welcome story = the five core needs
- **Decision:** each welcome screen states one value proposition tied to a need: shortage, consultation, delivery, availability (inspection is still to come).
- **Why:** the welcome has to answer "why this app?" in Sudan's context before asking for anything. Copy has to be a strong statement with a clear action.

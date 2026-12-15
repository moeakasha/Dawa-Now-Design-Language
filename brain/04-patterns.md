# 04 · Patterns

Reusable screen patterns. Pick one before you design a new screen; invent a new one only if none fits, and record it here.

Each pattern lists its **anatomy** (top to bottom), **when to use it**, **rules** and **live examples** (node IDs on the `Design Language` page, file `T0uBMAKGyg4A39ISbzV0fA`).

---

## PT-01 · Story Welcome
**Use for:** the first-run value story, before sign-in.
**Anatomy:**
1. Full-bleed photo
2. Story progress (4 segments, y 59)
3. Header: logo, "Dawa Now", ✕ (y 81)
4. Bottom dark-green gradient
5. Headline, 2 lines (y ≈ 619)
6. White pill CTA (y 719)
7. Home indicator

**Rules:**
- One need per screen.
- The headline is white Codec Pro Bold 33.4/39, two lines, sentence case.
- The CTA sequence is Next → Get started → Continue with Google.

**Examples:** section `75:370` (frames `75:391`, `75:371`, `75:410`, `75:431`, `75:455`).

## PT-02 · Form Step
**Use for:** collecting one piece of data (name, mobile number).
**Anatomy:**
1. Back (16, 63)
2. Step progress (centred, y 80)
3. Header: title and subtitle (y 120)
4. Input group (y ≈ 212–241)
5. Helper or legal text
6. Fade
7. Primary button (16, 714)

**Rules:**
- One input group, with the label above the field.
- Legal text sits just above the button when it's needed.
- The title is left-aligned, Bold 28/34.

**Examples:** Name `75:506`, Mobile `75:694`.

## PT-03 · Code Verification
**Use for:** OTP entry.
**Anatomy:** the PT-02 header, then 6 digit boxes, the resend row and the "Change number" link. The WhatsApp banner is mocked at the top.
**Rules:** see B5. The active box gets the green 1.5 border.
**Example:** Verify `75:715`.

## PT-04 · Intro / Permission Priming
**Use for:** before optional data or an OS permission (WhatsApp, location, notifications).
**Anatomy:**
1. Back and step progress
2. Centred illustration (~y 180–215, 120–220 px)
3. Centred title, Bold 30/36 (y 406)
4. Centred subtitle, 15/22 secondary (y 490)
5. Vertical stack at the bottom (y 680, gap 12): text button, then primary button

**Rules:**
- Task-led title.
- The benefit goes in the subtitle.
- There's always a defer option.
- The name suffix is allowed if the title still fits on 2 lines.

**Examples:** WhatsApp intro `75:673`, Location intro `75:529`, Notifications `75:545`.

## PT-05 · Yes/No Question
**Use for:** a binary profile question that changes the experience.
**Anatomy:** same as PT-04, but the title is a question and the buttons are answers.
**Rules:**
- Primary = *Yes, I do*. Text button = *No, I don't*.
- The subtitle gives examples to make the question concrete ("Like for diabetes, blood pressure…").

**Example:** Regular medicines `75:754`.

## PT-06 · Map Picker
**Use for:** choosing a delivery location.
**Anatomy:**
1. Full-bleed map
2. Header row: back, centred title, spacer (y 67)
3. Pill search field (y 105)
4. Delivery radius and pin
5. Current-location FAB (303, 650)
6. Pill CTA (24, 718)

**Rules:** the CTA is disabled until a pin is set (see B6).
**Examples:** empty `75:561`, pinned `75:590`.

## PT-07 · Bottom-Sheet Form
**Use for:** details that depend on a map or a selection, without leaving context.
**Anatomy:**
1. Sheet (inset 6 px from the sides)
2. Handle and ✕
3. Field stack (gap 16)
4. Pill CTA inside the sheet

**Rules:**
- Prefill whatever can be derived.
- Keep it to 4 fields or fewer.
- Fields use radius 8.

**Example:** Address sheet `75:619`.

---

## PT-08 · Payment Provider Sheets
Checkout or top-up screen stays visible under a 65% scrim. Sheets in order: **account details** (CIF/account + linked mobile, *Send code*) → **enter code** (6-box OTP, *Resend in 0:30*, *Pay / Top up {amount}*) → **confirming** (no handle, progress) → **success screen** or **failure sheet** (*Try again* / *Choose different method*). Specs: `05` §Checkout & payment. Reference: `249:6050`–`249:6450`.

## PT-09 · Success Screen
One anatomy for every completion: order placed, paid with wallet, top-up done. See `05` §Success screen. Content = what happened (title), what's next (subtitle), a summary card of 3 rows, one primary + one outlined secondary.

## PT-10 · Wallet Top-Up
Amount card (48 field + preset chips) → Sudanese bank & wallet apps list (PT row spec) or International tab → provider button (*Continue with Bankak · amount*) → PT-08 → PT-09. When topping up mid-checkout, the success screen offers *Complete order · amount* + *Review checkout*.

## Choosing a pattern
| You need to… | Use |
|---|---|
| Sell the value before sign-up | PT-01 |
| Collect one required value | PT-02 |
| Confirm ownership of a number | PT-03 |
| Ask for optional data or a permission | PT-04 |
| Ask a binary profile question | PT-05 |
| Pick a place | PT-06, then PT-07 |

# 05 · UI Element Specifications

Observed specs from the current screens (frame 375 × 812). Units are px.
**These are not tokens.** When tokens arrive, this file maps to them.

Reuse rule: clone these from existing screens rather than redrawing them (see `06` §Reuse).

---

## Frame & system
| Element | Spec |
|---|---|
| Frame | 375 × 812, white fill, clip content |
| Status bar | Instance `StatusBar`, 375 × 47, at the top |
| Home indicator | Instance `HomeIndicator`, 375 × 34, at y 778 |
| Side margin | 16 (form screens) · 24 (welcome CTA, map CTA) · 32 (centred intro text block) |

## Navigation
| Element | Spec |
|---|---|
| **Back button** | 36 × 36 circle (radius 18), fill `#F5F5F7`, 20 px arrow icon with a 1.67 black stroke. Position (16, 63) |
| **Map header row** | 334 × 24 at (17, 67), horizontal, gap 12: back arrow 24, centred title (Codec Pro Bold 15, −1%), 24 spacer |
| **Step progress** | Track 97 × 3, radius 2, `#EBEBEB`, centred at (139, 80). Fill width = 97 × step/total, radius 2. Fill colour is **brand green `#004133`** on some screens and black on others; this is inconsistent (see `09`) |
| **Story progress** | 343 × 3 at (16, 59), horizontal, gap 4. Each of the 4 segments is ~83 × 3, radius 999, white at 25%. Fill ("Elapsed") is white: full on past segments, 32 px on the current one |
| **Welcome header** | 343 × 24 at (16, 81): logo, "Dawa Now" (Codec Pro Bold 16/24, white), ✕ on the right |

| **Bottom navigation (glass)** | Floating, centred, 4 px above the home indicator: a **glass pill** (light frosted fill at 78%, white 1 px stroke, 24 background blur, soft shadow, radius 32) holding 3 tabs (**Home · My orders · Consult**), plus a separate **glass circle** 64 for **Cart** with a green count badge, 10 apart. Tabs 84 × 56: a **filled** 26 icon over a 12 SemiBold label. Active: brand green icon and label on a 6% black inner pill. Inactive: ink. A white fade sits behind it. **Profile stays in the top bar.** *(Designer's reference, 2026-12-09; supersedes the plain Spoon-style bar)* |

## Text blocks
| Element | Spec |
|---|---|
| **Step header** | Vertical auto-layout, gap 8, width 343, at (16, 120). Title Bold 28/34 −1% `#121212`; subtitle Regular 15/22 `#6E7171` |
| **Intro title** | Centred, Bold 30/36, width 311–342, top at y 406, 2 lines max |
| **Intro subtitle** | Centred, Regular 15/22 `#6E7171`, width ~310, top at y 490 |
| **Welcome headline** | Left, Bold 33.4/39 −2%, white, width 339, at (20, 619) |
| **Legal line** | Regular 14/18 with links Bold 14/18, width 330, just above the primary button (y ≈ 631–655) |

## Inputs
| Element | Spec |
|---|---|
| **Input group** | Vertical, gap 8–12: label, then field |
| **Label** | Codec Pro Bold 13/16, `#121212` |
| **Text field** | 343 × 56, radius 12 (8 inside sheets), white fill, 1 px `#D9D9D9` border. Horizontal, padding 14–15, centred vertically. Value Regular 16 `#121212`; placeholder `#9E9EA1` |
| **Clear button** | 18 px circle icon, right side, shown while there's a value |
| **Phone field** | Text field with "+249" (Bold 16), a 1 × 24 `#D9D9D9` divider, then the number (Regular 16) |
| **Helper text** | Regular 13, `#6E7070`, 12 below the field |
| **Search field** | 341 × 48, pill (radius 999), 1 px `#D9D9D9`, 20 px search icon, placeholder Regular 14 |
| **OTP digit box** | 50 × 56, radius 12, 1 px `#D9D9D9`. Active: 1.5 px `#004133`. Digit Bold 22. 6 boxes spread across 343 |
| **Resend row** | "Didn't get it?" Regular 14 `#6E7070`, then a 6 gap, then "Resend in 0:24" Bold 14 |
| **Text link** | Bold 14, brand green `#004133` ("Change number") |

## Buttons
| Element | Spec |
|---|---|
| **Primary button** | 343 × 52, radius 26, fill `#111111`, centred label Codec Pro Bold 16/22 white. At (16, 714) |
| **Pill CTA (map / sheet)** | 327 × 50–52 (339 in the sheet), full pill radius, fill `#111111`, label Bold 18/26 white |
| **Disabled CTA** | Same shape, light grey fill, faded label (seen on the empty map state) |
| **Text button** | Label Bold 16/22 `#111111`, centred, full width. Sits 12 above the primary in a vertical stack (343 × 86 at y 680) |
| **Welcome CTA** | 327 × 52 pill, white fill, label Alexandria Medium 18/26 black. The Google variant has the G logo before the label |
| **Current-location FAB** | 48 × 48 circle, black fill, white `near_me` icon 24. At (303, 650) |
| **Fade** | 375 × 150 white linear gradient (transparent → white) at y 662, behind the bottom actions |

## Containers
| Element | Spec |
|---|---|
| **Bottom sheet** | Floating inset sheet: x 7, width 361, radius 12, white, padding 12 (16 top/bottom on the failure sheet). Gap 16 for list sheets, 24 for sheets with a logo/illustration. Handle 36 × 5, radius 3, `#D9D9D9`, centred 12 from the top. **No ✕**: closes by handle/scrim. Sits on the bottom (≈ y 780 bottom edge) and covers the CTA beneath. Scrim black 65% |
| **WhatsApp banner (mock)** | 357 × 109, radius 12, white at 95%. Meta row: app icon 21, "WhatsApp" Regular 13 `#4D4D4D`, timestamp. Body: Alexandria 15 (code in Bold, the rest Light) |

## Illustration & media
| Element | Spec |
|---|---|
| **Intro illustration** | Centred, 120–222 px, top ≈ y 181–215. Rounded or circular soft backdrop |
| **Map pin** | 38 px circle, pink gradient, 2.7 white stroke, white home icon 23 |
| **Delivery radius** | ~257 px circle, soft pink radial gradient |
| **Welcome photo** | Full-bleed, plus a dark-green ellipse/gradient over the bottom ~45% |


## Checkout & payment · source of truth: section `249:5483` *(2026-12-15)*
Every payment, wallet and top-up journey copies these specs exactly.
| Element | Spec |
|---|---|
| **Top bar** | Back 36 × 36 circle, white 54%, 1 px `#E9E9E9`, at (16, 63). Small centred label Codec Bold 16 (e.g. "Checkout", "Top up Wallet") |
| **Section label** | Regular 11 `#6E7070`, four leading spaces, 8 above its card |
| **Card** | 359 wide (inset 8), radius 17, white, no border, padding 12, gap 4 between rows |
| **List row** | Padding 12 top/bottom, 0 sides, gap 12. 32 round icon: soft grey `#636363` 5% with a black 16 glyph (brand logos — Bankak, Fawry, Apple Pay — keep their image). Text stack: caption Regular 11 `#6E7070` **above** value Bold 14 `#111`. Right side: Bold 12 meta, green underlined *Change*/*Copy* link, or a 22 check selector. 1 px `#EFEFEF` bottom line, none on the last row. No row tint, no badges |
| **Check selector** | 22 circle. On: `#111` fill + white check. Off: white, 1.5 px `#CCCCCC` |
| **Field** | Label Regular 11 grey, 6 above. Input 48 high, radius 12, white, 1 px `#D9D9D9`, padding 0 14 |
| **OTP** | 6 boxes 48 × 56, radius 12, 1 px `#D9D9D9`; active box 1.5 px `#004133`. Spread across the sheet width |
| **Sheet header** | Logo 56 circle, then title Bold 16 + subtitle Regular 12 grey, centred. Logo→text gap 16 (details) or 12 (OTP) |
| **Sheet button** | Full sheet width (337) × 52, radius 26, `#111`. Payment-provider sheets stay black; Bankak red `#B21E2A` only on the checkout entry button |
| **Confirming sheet** | No handle. Logo 56, title + "Please don't close the app", progress track 160 × 3 |
| **Failure sheet** | Error illustration, *Payment Failed*, reassurance, black *Try again* + underlined *Choose different method* |

## Success screen · benchmark `249:6651`
Mint gradient top (`#E8F1ED` → transparent, 615 high) · check mark: 104 white-56% ring, 68 `#004133` circle, white check · message at y 234, 311 wide: title Bold 24, subtitle Regular 14 grey, gap 8 · summary 28 below: section label + card of list rows (above) · optional green *Download Invoice* link centred in the card · bottom actions at y 659: black primary 343 × 52 + outlined secondary 343 × 46 (`#D9D9D9`). Used by order placed (Bankak, cash, wallet) and wallet top-up success.

## Invoice · benchmark `249:6565`
Header card (key/value rows, Regular 12 / Bold 12.5, line height 16) · itemized medicines card (42 image radius 10, name Bold 13.5/17, details Regular 11.5/15, amount Bold 13.5/17, `#EFEFEF` dividers) · payment & totals card (method row with 32 icon + *Confirmed* green, totals Regular/Bold 12.5/16, *Total Paid* Bold 14.5 / 16). Gap 8 between cards, no borders.

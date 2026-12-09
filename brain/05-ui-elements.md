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
| **Bottom sheet** | 363 wide, inset 6 from the sides, white, top corners rounded. Vertical, padding 12/12/12/24, gap 24. Handle 36 × 5 radius 3, centred at top 12. ✕ 24 at the top-right |
| **WhatsApp banner (mock)** | 357 × 109, radius 12, white at 95%. Meta row: app icon 21, "WhatsApp" Regular 13 `#4D4D4D`, timestamp. Body: Alexandria 15 (code in Bold, the rest Light) |

## Illustration & media
| Element | Spec |
|---|---|
| **Intro illustration** | Centred, 120–222 px, top ≈ y 181–215. Rounded or circular soft backdrop |
| **Map pin** | 38 px circle, pink gradient, 2.7 white stroke, white home icon 23 |
| **Delivery radius** | ~257 px circle, soft pink radial gradient |
| **Welcome photo** | Full-bleed, plus a dark-green ellipse/gradient over the bottom ~45% |

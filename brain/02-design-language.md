# 02 · Design Language

How Dawa Now sounds and looks. These are observed values at foundation stage, **not tokens**.

---

## 1. Voice
Dawa Now sounds like a **trusted local pharmacist who's also good with phones**: knowledgeable, warm, quick and never preachy.

| We are | We are not |
|---|---|
| Clear and direct | Clinical or bureaucratic |
| Warm and personal (we use your name) | Over-familiar or jokey about health |
| Confident about what we do | Hype-y ("revolutionary", "best ever") |
| Honest about data and channels | Vague ("we may use your info…") |

**Tone shifts by moment:**
| Moment | Tone | Example |
|---|---|---|
| Welcome / value | Bold, aspirational, short | "Certified pharmacist in your pocket" |
| Onboarding task | Direct, helpful | "Enter the code" |
| Asking for data | Transparent | "We'll only use it for order updates." |
| Permission ask | Benefit-first, low pressure | "Get refill reminders, order updates and replies from your pharmacist." |
| Error / problem | Calm, actionable | *(not designed yet; see `09`)* |

## 2. Copy rules

### Titles
1. **Task-led and verb-first** for steps and permission screens: *Add…*, *Enter…*, *Turn on…*. *Why:* see learning L-007.
2. **Questions stay questions** when the screen asks for a decision: "Do you take Regular Medicines?"
3. **Sentence case** with **key nouns capitalised** for emphasis: "Add your Delivery Location", "Add your mobile & WhatsApp Number", "Do you take Regular Medicines?". *Why:* learning L-008.
4. **No all caps.** All-caps headlines were tested on the welcome story and replaced (decision D-003).
5. **Two lines maximum** at title size. If it wraps to three, shorten the copy or drop the name. Don't shrink the type.
6. **Personalise with the first name** where it fits: "Add your Delivery Location, Mohammed".

### Subtitles
- Carry the **why** or the **benefit**, in one sentence, ending with a full stop.
- Name the channel or the use: "We'll send you a verification code on WhatsApp."

### Buttons
| Type | Rule | Examples |
|---|---|---|
| Primary | Verb + object, says exactly what happens | *Add mobile number*, *Set my location*, *Turn on notifications*, *Save address*, *Confirm location*, *Verify* |
| Generic step | *Continue* only on simple form steps | *Continue* |
| Defer (text button) | Soft and honest, never guilt-trips | *Maybe later*, *Skip for now*, *Not now* |
| Answer | First-person answers | *Yes, I do* / *No, I don't* |
| Welcome | *Next* → *Get started* → *Continue with Google* | |

### Money
- Amount first, then the currency as a smaller suffix: **14,700** <sub>SDG</sub>. The suffix is the same weight and colour at about ⅔ size (12 → 8, 18 → 12). Use thousands commas and no decimals.
- Never write "SDG 14,700". *(Designer rule, 2026-12-10, from `219:15066`)*

### Microcopy
- Helper text sits under fields and is reassuring: "We'll only use it for order updates."
- Placeholders show a realistic example: "e.g. near the mosque, house 12".
- Legal text is one line, with links in bold: "By continuing, you agree to Dawa Now **Privacy Policy** and **Terms & Conditions**."
- Use curly apostrophes and quotes (’ “ ”), never straight ones.
- The 🏡 emoji is allowed sparingly for warmth in user-owned labels (saved places). It never appears in titles or buttons.

### Words we use
| Use | Avoid |
|---|---|
| medicine | drugs, meds (in UI) |
| pharmacist | doctor (unless it's a doctor) |
| order | purchase, transaction |
| delivery location | shipping address |
| verification code | OTP (in UI copy) |
| mobile number | phone, cell |

## 3. Language & direction
- The current UI copy is **English**. The team works in Arabic and English, and the core needs were defined in Arabic.
- Arabic / RTL support is **not decided** (see `09`). Until it is, write copy that translates cleanly: avoid idioms and puns.

## 4. Visual language

### Character
**Calm, clinical-clean, warm accents.** White working screens with near-black type for the tasks. Deep pharmacy green and real photography for brand moments. Pink/magenta only as an accent (map pins, the notification illustration, the welcome photo).

### Colour roles (observed values)
| Role | Value | Used on |
|---|---|---|
| Brand green | `#004133` | Step progress fill, active OTP box, text links ("Change number") |
| Brand green, deep | `#003A2C` / `#132E18` | Welcome background gradients |
| Ink / primary action | `#111111` | Primary buttons, text buttons |
| Text primary | `#121212` / `#000000` | Titles, field values, labels |
| Text secondary | `#6E7171` | Subtitles, helper text |
| Placeholder | `#9E9EA1` | Field placeholders |
| Line / border | `#D9D9D9` | Field borders, dividers, search field |
| Surface subtle | `#F5F5F7` | Back button circle |
| Progress track | `#EBEBEB` | Step progress track |
| Background | `#FFFFFF` | All working screens |
| On dark | `#FFFFFF` (story track at 25%) | Welcome text, story progress |
| Accent | Pink/magenta gradient | Map pin, delivery radius, notification bell |
| WhatsApp | `#26D266` | WhatsApp illustration only |

> ⚠️ Primary buttons are currently **ink `#111111`**, not green. Green was used briefly and changed back. Don't recolour buttons green without asking (see `09`).

### Typography (observed)
| Style | Spec | Use |
|---|---|---|
| Welcome headline | Codec Pro Bold 33.4/39, −2% | Welcome story, white on dark |
| Intro title (centred) | Codec Pro Bold 30/36 | Permission and question screens |
| Step title | Codec Pro Bold 28/34, −1% | Form steps |
| Body / subtitle | Codec Pro Regular 15/22 | Subtitles |
| Field value | Codec Pro Regular 16/22 | Inputs |
| Button label | Codec Pro Bold 16/22 (18/26 on pill CTAs) | Buttons |
| Field label | Codec Pro Bold 13/16 | Above inputs |
| Small / legal / search | Codec Pro Regular 14/18 (links Bold 14/18) | Legal line, search placeholder |
| Helper | Codec Pro Regular 13 | Under fields |
| OTP digit | Codec Pro Bold 22 | Code boxes |
| Brand wordmark | Codec Pro Bold 16/24 | "Dawa Now" in the welcome header |
| Welcome CTA | Alexandria Medium 18/26 | White pill buttons on welcome *(inconsistent; see `09`)* |
| System | SF Pro Text | Status bar only |

**Fallback:** Outfit, same weight, wherever Codec Pro can't be loaded (agents via MCP). See `06`.

### Line height & text stacks *(2026-12-15)*
- Give text **fixed pixel line heights**, as in the BOK invoice: 10.5→14 · 11.5→15 · 12.5→16 · 13.5→17 · 14.5→19 · 16→20 · 24→30.
- **Never leave Codec Pro on Auto line height with a 1–2 px gap:** Codec's Auto box is smaller than its glyphs, so a title and its caption collide. Until fixed line heights are applied, caption/value stacks use a 6–7 px gap.
- Frames that hold text **don't clip content** (Auto-height Codec glyphs overflow their box). Only screens clip.

### Imagery
- **Welcome:** full-bleed, high-quality photography in a **green set**: real pharmacists, real medicine packs, hands passing a parcel. The bottom fades into deep green so white type reads. Faces are local and warm.
- **Onboarding intros:** soft 3D-style spot illustrations, about 120–220 px, centred above the title (WhatsApp logo, map pin, pill bottles, notification bell).
- **Maps:** muted grey basemap with a pink delivery radius.

### Shape
- **Pills** for primary actions (radius = half the height).
- **17** on cards, **12** on inputs, sheets, OTP boxes and banners. Buttons are pills (radius = half the height).
- **Corner smoothing 100% (iOS-style) on every rounded corner.** Circles excepted (no effect). *(Designer rule, 2026-12-15)*
- **Circles** for icon buttons (back, current location).

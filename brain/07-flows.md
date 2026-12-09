# 07 · Flows & Screen Inventory

---

## 1. Product map (from Discovery · Product Map `15:398`)

```
Start → Welcome story → Login / Sign-up
          ├─ Google Auth / Social
          │     ├─→ (Can we link it with National ID, Insurance?)
          │     └─→ Mobile number · Verification · Address · Name · National ID · Additional document?
          │             ├─→ Subscriptions?  (decision)
          │             └─→ Home
Home
 ├─ Search → Search retrieval → Show results → Place order → Delivery (options) → Payment → Tracking
 │                         └─ Not found? → Request special medicine
 │     Payment options: Bank (BOK), Visa/Mastercard, Apple Pay? · balance transfer · VAT 15%
 ├─ Near pharmacies / from networks ─┐
 │   Search retrieval ───────────────┴→ Upload files / update source of truth → Manual operations
 ├─ Online consultations → Booking → Chat
 ├─ Contact channels / hotlines
 ├─ Orders history → Tracking
 └─ Profile → Personal information · Upgrade account · Privacy policy · Terms · Delete account · Link your account
```

## 2. Onboarding data requirements (Onboarding page, section `21:1260`)
- Mobile number, plus verification
- Address
- Name
- National ID
- Additional document?
- Open: subscriptions? Can we link it with National ID and insurance?

What's designed so far covers name, mobile, verification, address, regular medicines and notifications. **National ID, documents, insurance and subscriptions aren't designed yet.**

## 3. Current onboarding flow (Design Language · `Onboarding · Pharma` `75:505`)

```
Welcome story (5) ─→ Continue with Google
   └─→ 01 Name ─→ WhatsApp intro ─→ Mobile ─→ Verify (WhatsApp OTP)
         ─→ Location intro ─→ Map (empty) ─→ Map (pinned) ─→ Address sheet
         ─→ Regular medicines? ─→ Notifications ─→ Home (TBD)
```

## 4. Screen inventory
All on the `Design Language` page (`75:369`). Order = canvas order, left to right.

### Welcome Screens · section `75:370`
| # | Node | Headline | CTA | Need |
|---|---|---|---|---|
| 1 | `75:391` | Find any medicine from your phone | Next | نقص |
| 2 | `75:371` | Certified pharmacist in your pocket | Next | استشارة |
| 3 | `75:410` | Order in seconds, get it at home | Get started | توصيل |
| 4 | `75:431` | Your pharmacy is only one tap away | Continue with Google | توفر |
| 5 | `75:455` | Your pharmacy is only one tap away (alternative photo) | Continue with Google | توفر |
| — | `75:479` | Variant: Find any medicine… with "Support?" | Continue with Google | exploration |

### Onboarding · Pharma · section `75:505`
| Step | Node | Frame name (current) | Pattern | Title |
|---|---|---|---|---|
| 1 | `75:506` | 01 · Onboarding · Name | PT-02 | What's your name? |
| 2 | `75:673` | 01 · Onboarding · Plan setup *(legacy name)* | PT-04 | Add your mobile & WhatsApp Number |
| 3 | `75:694` | 01 · Onboarding · Mobile | PT-02 | Enter your Mobile WhatsApp number |
| 4 | `75:715` | 02 · Onboarding · Verify | PT-03 | Enter the code |
| 5 | `75:529` | Locations | PT-04 | Add your Delivery Location, Mohammed |
| 6 | `75:561` | Locations | PT-06 | Map, empty (Confirm disabled) |
| 7 | `75:590` | Locations | PT-06 | Map, pinned |
| 8 | `75:619` | Locations | PT-07 | Address sheet: Save as / City / Area / Landmark |
| 9 | `75:545` | Locations | PT-04 | Turn on Notifications, Mohammed |

### Standalone on Design Language
| Node | Frame | Pattern | Notes |
|---|---|---|---|
| `75:754` | Locations | PT-05 | Do you take Regular Medicines? (sits before Notifications in the flow) |
| `75:770` | 01 · Onboarding · Name | PT-02 | Name variant |
| `75:789` | 01 · Onboarding · Name | — | "Home?" placeholder: Home isn't designed yet |

> Keep this table current. Every new screen gets a row with its node ID.

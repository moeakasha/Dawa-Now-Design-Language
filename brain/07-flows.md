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

### Home · Dawa Now · section `81:243` *(agent draft, 2026-12-09, awaiting designer refinement)*
Based on the designer's benchmark (section `79:1032` on Design Language).
| Node | Frame | Content (top to bottom) |
|---|---|---|
| `81:244` | 01 · Home · Full scroll | Mint immersive top: profile (left), "Dawa Now" + "Deliver to Home, Al Riyadh ⌄" (centre), notifications with badge (right) · glowing search with a scan-prescription quick action · banner "Hi Mohammed," with a refill reminder and *Refill now* · 5 categories (Prescription, Reorder, Chronic, Vitamins, Baby care) · Your regular medicines (supply cards with *Refill*) · Ask a pharmacist (green card, *Start chat*) · Pharmacies near you · floating dark bottom nav (Home, Search, Consult, Orders) |
| `81:584` | 02 · Home · Viewport | The same at 375 × 812 (first screen) |

### Agentic Ecommerce · Quick search & cart · section `93:394` *(agent draft, refined 2026-12-09)*
The whole first-run experience is the onboarding. Sign in → search → cart → mobile → verify → location. Mobile number and location are asked **only when needed for delivery**.
| Node | Frame | Content |
|---|---|---|
| `93:395` | 01 · Welcome · Auto story | Auto-advancing story · Support · Continue with Google (no Next) |
| `93:435` | 02 · Quick search · Landing | "Find your Medicine, Mohammed" · glowing search with a soft scan button · 4 suggestion chips · *Skip for now* (no back button) |
| `93:483` | 03 · Quick search · Typing | Live results · + per result · keyboard |
| `95:436` | 04 · Quick search · Added to cart | + becomes a − n + stepper · cart bar "2 items · View cart" (no total) |
| `95:593` | 05 · Cart · Review | Steppers · Prescription tag · *Add another medicine* · *Continue* (no total, no address) |
| `107:548` | 06 · Checkout · WhatsApp intro | Designer's WhatsApp illustration screen · order-context subtitle · *Add mobile number* (no defer: needed for delivery) |
| `100:526` | 07 · Checkout · Mobile number | "Enter your Mobile Number" · *Send code* |
| `100:561` | 08 · Checkout · Verify | WhatsApp OTP |
| `107:583` | 09 · Checkout · Location intro | Designer's location illustration screen · *Set my location* (no defer) |
| `100:600` | 10 · Checkout · Delivery location | Map + pin · *Confirm location* |
| `100:629` | 11 · Checkout · Address details | Bottom sheet · *Save address* → next: delivery options + total *(not designed)* |
| `95:730` | 12 · Home · After skip | "Set delivery location" · "Looking for a medicine?" banner · empty regular-medicines card · 5-tab bar |
| `100:683` | 13 · Home · Cart in progress | Same, with a count badge on the Cart tab |

### Checkout · in designer's section `143:10064` *(agent draft, 2026-12-10)*
Benchmarked on Uber and HungerStation: one review-and-pay screen, with changes in sheets.
| Node | Frame | Content |
|---|---|---|
| `169:1224` | 12 · Checkout · Review & pay (Bankak) | Deliver to / Contact (Change) · Standard vs Express · Payment: Bankak (BOK) or Cash on delivery · Prescription photo · Total (first time shown) · red **Pay with bankak** button |
| `169:1329` | 13 · Checkout · Cash on delivery | Same, with a black *Place order* button |
| `169:1433` | 14 · Change location sheet | 🏡 Home / 🏢 Work · *Add new location* (→ map flow) |
| `169:1556` | 15 · Change number sheet | Mine / Mum · *Add another number* |
| `169:1678` | 16 · Add another number sheet | Name + mobile (+249) · *Save number* |
| `169:1787` | 17 · Confirm with Bankak sheet | Merchant, account, amount · approve in the Bankak app · red *Pay SDG 14,700* |
| `169:1899` | 18 · Order placed | Success · *Track order* + *Back to home* |

### Checkout Bankak · section `249:5483` · **source of truth** *(designer final, 2026-12-15)*
| Node | Frame |
|---|---|
| `249:5484` | Container (full checkout scroll, 982) |
| `249:5602`, `249:5700` | 12 · Checkout · Review & pay (Bankak) |
| `249:5821` | 14 · Change number sheet |
| `249:5942` | 15 · Add another number sheet |
| `249:6050` | 20 · Bankak · Account details |
| `249:6192` | 21 · Bankak · Enter code |
| `249:6337` | 22 · Bankak · Confirming payment |
| `249:6450` | 23 · Bankak · Payment failed |
| `249:6651`, `249:6712` | 16 · Order placed (benchmark success screen) |
| `249:6565` | 25 · Order · Invoice view |

### Wallet Checkout · section `249:6793` *(aligned to `249:5483`, 2026-12-15)*
| Node | Frame |
|---|---|
| `249:6794` | Checkout default |
| `249:7033` | Wallet low balance → *Top up Wallet & Pay* |
| `249:6912` | Wallet selected, sufficient balance → *Pay with Dawa Now Wallet* |
| `249:7154` | Other payment methods sheet (Bankak, Fawry, O-Cash, MyCashi) |
| `249:7315` | Top up Wallet · amount (red *Topup … with Bankak*) |
| `249:7361` → `249:7538` → `249:7426` | Bankak details → code → confirming |
| `249:7481` | Top-up failure |
| `249:7608` | Topped up, ready to complete order (*Complete order · 14,700 SDG* / *Review checkout*) |
| `249:7660`, `249:7816` | Order placed / Paid with Wallet |
| `249:7725` | Invoice (paid with wallet, incl. 2% Health Cashback) |

### Main Wallet Top-Up · section `249:7868` *(aligned 2026-12-15)*
| Node | Frame |
|---|---|
| `249:8061` | Dawa Now Wallet (balance card, recent activity) |
| `249:7869` | Top up · Inside Sudan (Sudanese bank & wallet apps) |
| `249:7963` | Top up · International (Apple Pay, Google Pay, Visa/Mastercard) |
| `249:8168` → `249:8296` → `249:8422` | Bankak details → code → confirming |
| `249:8534` | Topped up, no order (*Continue to Wallet* / *Back to home*) |

> Keep this table current. Every new screen gets a row with its node ID.

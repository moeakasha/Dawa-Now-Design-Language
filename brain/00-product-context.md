# 00 · Product Context

## What Dawa Now is
A simple mobile app for ordering medicine online in **Sudan**: find a medicine, check with a pharmacist, order it and get it delivered.
"Dawa" (دواء) means *medicine*.

## The market reality it designs for
| Reality | What it means for the design |
|---|---|
| Medicine shortages are common | Search has to cover pharmacies and networks; *"Not found? Request it"* is a planned path |
| Counterfeit and poorly stored medicine is a worry | Trust signals matter: certified pharmacists, verified sources |
| Addresses are landmark-based, not street-numbered | Address capture relies on map pins and a landmark field |
| WhatsApp is the default messaging channel | Verification codes and updates go through WhatsApp |
| Mobile numbers use +249 | The phone field is pre-set to +249 |
| Many patients have chronic conditions | Refill reminders and regular medicines are first-class |

## The five core needs (the product's foundation)
The welcome story and the value propositions come from five needs the team named in Arabic:

| Need | Arabic | Value proposition | Where it shows up |
|---|---|---|---|
| Shortage | نقص | Find any medicine from your phone | Welcome 1 · Search |
| Availability | توفر | Your pharmacy is only one tap away | Welcome 4–5 · Near pharmacies |
| Consultation | استشارة | Certified pharmacist in your pocket | Welcome 2 · Online consultations, chat |
| Inspection | تفتيش | Checked, genuine medicine | Trust copy · verification (not yet a screen) |
| Delivery | توصيل | Order in seconds, get it at home | Welcome 3 · Delivery, tracking |

## Who uses it
- **Patients ordering for themselves.** Quick reorders and urgent single items.
- **Chronic-condition patients**, e.g. diabetes or blood pressure. They need regular refills and reminders.
- **Carers ordering for family.** Saved addresses such as 🏡 Home.

Persona research hasn't been done yet; see `09-open-questions.md`.

## Product areas (from the Product Map)
Onboarding → Home → Search → Results → Place order → Delivery → Payment → Tracking.
Also: Online consultations (booking, chat), near pharmacies, order history, contact channels and hotlines, and Profile.
Full map with connections: `07-flows.md`.

## Current design scope
| Area | State |
|---|---|
| Welcome story (5 screens) | Designed, copy refined |
| Onboarding (name, mobile, OTP, location, address, regular medicines, notifications) | Designed, being refined |
| Home and everything after | Not started (a "Home?" placeholder frame exists) |

## Naming
- Product name on screen: **Dawa Now**.
- Figma file name: **Pharma-App**. That's legacy and stays as is.
- "Luqta" appears in the WhatsApp OTP mock. It isn't settled; see `09-open-questions.md`.

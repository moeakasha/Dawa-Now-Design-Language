# 03 · Behaviours

How things move, respond and decide. Where a behaviour isn't designed yet it's marked **TBD**; don't invent it silently.

---

## B1 · Welcome story
| Aspect | Behaviour |
|---|---|
| Format | Instagram-style story, 4 segments at the top |
| Progress | Segments before the current one are full, the current one is partly filled (it animates while showing), later ones are empty |
| Advance | Tap **Next**, or the story auto-advances when the segment fills *(timing TBD)* |
| Exit | ✕ in the header skips the story |
| Ending | The last screen's CTA starts authentication (**Continue with Google**) |
| Copy | One value proposition per screen, mapped to a core need (`00`) |
| *Why* | Five-second value framing before asking for anything (P1) |

## B2 · Onboarding steps (forms)
| Aspect | Behaviour |
|---|---|
| Layout | Back (top-left), step progress (top-centre), title and subtitle, one input group, primary button pinned to the bottom |
| Primary button | Pinned 46 px above the bottom edge, with a white **fade** behind it so scrolled content tucks under |
| Enabled state | Enabled once the input is valid *(validation rules TBD per field)* |
| Back | Always available and keeps entered data |
| Progress | Step progress fills proportionally (1/4, 2/4…) *(the step count changed as the flow shrank; recheck when it settles)* |
| Keyboard | Opens with the first field focused; the primary button rides above the keyboard *(TBD in specs)* |

## B3 · Intro / permission screens
Used before any OS permission or optional data (WhatsApp number, location, notifications).
| Aspect | Behaviour |
|---|---|
| Structure | Illustration, then a centred task title, then a benefit subtitle, then the primary action, with a text-button defer above it |
| Primary | Does the thing (*Add mobile number*, *Set my location*, *Turn on notifications*). For notifications it triggers the OS prompt |
| Defer | Always present (*Maybe later* / *Skip for now* / *Not now*). Moves on without penalty |
| Re-ask | Deferred items are re-asked **in context** later, e.g. location at checkout or notifications after the first order *(TBD)* |
| *Why* | P1, P8 |

## B4 · Question screens
| Aspect | Behaviour |
|---|---|
| Structure | Same layout as B3, but the title is a question |
| Buttons | Primary = **Yes, I do**. Text button = **No, I don't** |
| Branch | *Yes* → regular-medicines setup *(TBD)*, then the notifications priming makes sense. *No* → continue |
| *Why* | P9: both answers are data |

## B5 · Mobile number + WhatsApp verification
1. **Intro:** "Add your mobile & WhatsApp Number". Can be deferred with *Maybe later*.
2. **Entry:** the +249 prefix is fixed (shown, not typed), with a divider before the number field. Helper: "We'll only use it for order updates."
3. **Send:** *Continue* sends a code **through WhatsApp**.
4. **Verify:** 6 boxes.
   - Typing auto-advances; the active box gets the green border.
   - The WhatsApp notification appears as a system banner (mocked at the top of the frame) and the code autofills from it *(autofill TBD)*.
   - "Didn't get it? **Resend in 0:24**": the countdown, then the resend link becomes active.
   - "**Change number**" (green link) goes back to entry with the number kept.
   - *Verify* is enabled when all 6 digits are in.
- *Why WhatsApp:* it's the dominant channel in Sudan; SMS delivery is unreliable (P6). The same number is used for mobile **and** WhatsApp (L-010).

## B6 · Delivery location
1. **Intro:** "Add your Delivery Location, {Name}". *Set my location* / *Skip for now*.
2. **Map**, empty state:
   - Header with a back arrow, the "Delivery location" title and a search field: "Search area or street".
   - A floating **current-location** button sits bottom-right.
   - *Confirm location* stays **disabled** until a pin is set.
3. **Map**, pinned:
   - The pin (home icon) sits inside a pink delivery radius.
   - *Confirm location* is enabled.
4. **Address details:** a bottom sheet slides up over the map.
   - Fields: Save as (prefilled "🏡 Home"), City, Area, Street & nearby landmark.
   - City and Area are **prefilled from the pin**; the landmark is typed.
   - *Save address* saves it; ✕ or a swipe down returns to the map.
- *Why landmark:* Sudanese addresses are described by nearby landmarks (P6). The radius tells users whether they're inside the delivery coverage *(rules TBD)*.

## B7 · Notifications
- Shown after the regular-medicines answer, because refill reminders are its strongest reason.
- *Turn on notifications* triggers the OS prompt; *Not now* continues.

## B8 · Personalisation
- After the name step, the first name appears in intro titles (location, notifications).
- If no name has been given, drop the ", {Name}" suffix. Never show an empty placeholder.

## B9 · States still to design (TBD)
Loading · errors (wrong code, network, location denied, out-of-coverage) · empty states · success confirmations · offline behaviour.
Until they're designed, follow P5: be calm, say what happened and give one clear next action.

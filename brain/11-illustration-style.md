# 11 · Illustration Style

How Dawa Now uses illustration. This is written from the four spot illustrations in the current design. The style is **forming, not final**: the observed facts are marked as such, and the guidelines are a proposed direction for the designer to confirm.

---

## 1. Where illustration lives (and where it doesn't)
| Surface | Visual | Why |
|---|---|---|
| Welcome story | **Photography**, never illustration | Real pharmacists and real packs build trust (P5) |
| Intro / permission / question screens (PT-04, PT-05) | **Spot illustration** | Explains an abstract ask (location, notifications, regular medicines) at a glance |
| Form steps, OTP, maps, sheets | **None** | The task is the focus (P3) |
| Empty / error / success states | Spot illustration *(not designed yet)* | Softens moments that would otherwise be dead ends |

## 2. Current set (observed)
| Screen | Node | Subject | Treatment |
|---|---|---|---|
| WhatsApp intro | `75:685` (in `75:673`) | WhatsApp logo | Brand mark as is: flat green circle, white glyph, 121 px |
| Location intro | `75:537` (in `75:529`) | Blue map pin over a road map, green route line | Soft 3D: glossy blue gradient pin, soft shadow, inside a pale grey circular backdrop, 168 px |
| Regular medicines | `75:762` (in `75:754`) | Pill bottles, a blister pack and floating capsules on a shelf | Flat shapes with vibrant gradients (orange→red, cyan→white, iridescent blister), no outlines, 222 × 144 |
| Notifications | `75:553` (in `75:545`) | Grey phone with a magenta speech bubble holding a white bell | Flat, solid colours, no outlines, 222 × 149 |

**Honest read:** the set mixes three treatments: a brand logo, soft 3D, and flat gradient. What they share: **no outlines, rounded friendly geometry, saturated accents on white, one clear subject**.

## 3. Style direction (proposed, to confirm)
**"Flat-plus":** flat vector shapes with soft gradients and a hint of depth. Friendly and modern, clinical but not cold.

| Attribute | Guideline |
|---|---|
| Form | Rounded, simplified geometry. Pills, bottles, phones and pins reduced to their essential shapes |
| Line | **No outlines.** Shapes are defined by colour and gradient only |
| Depth | Subtle: soft linear gradients, at most one soft drop shadow beneath the hero object. No heavy 3D renders |
| Colour | A vibrant accent family on white: magenta/pink, orange, cyan, blue and the WhatsApp/route green. Brand deep green `#004133` can be used as a grounding colour. Max 3–4 hues per illustration |
| Composition | **One hero object** plus 1–2 supporting elements (floating capsules, a route line). Centred, with breathing room |
| Backdrop | Either none, or a pale circular backdrop (like the location pin). **Pick one for the whole set** (see Q-17) |
| Detail | Low. Readable at 120 px. No tiny labels; blank label shapes are fine (like the bottle labels) |
| Text | Never put words inside an illustration |
| People | None. Photography handles people (welcome); illustrations handle objects and ideas |
| Brand marks | Third-party marks (WhatsApp, Google) are used as is, unmodified, never redrawn in our style |

## 4. Subject library (metaphors to reuse)
| Topic | Hero object | Supporting |
|---|---|---|
| Location / delivery address | Map pin | Route line, roads |
| Notifications / reminders | Bell in a speech bubble | Phone |
| Regular medicines / refills | Pill bottle | Blister pack, capsules |
| Consultation | Speech bubbles / pharmacist badge | Pill, cross |
| Delivery / tracking | Parcel / scooter | Route line, pin |
| Verification / inspection (تفتيش) | Shield with a check | Pill bottle |
| Search / not found | Magnifier over a bottle | Question mark shape |
| Success | Check in a circle | Confetti capsules |

## 5. Specs
| | |
|---|---|
| Size on screen | 120–222 px wide. Height ≤ 170 |
| Position | Centred horizontally, top at ≈ y 180–215, ending ≥ 50 px above the title (y 406) |
| Source | Vector preferred (SVG / Figma vectors). Raster PNG @3x accepted for now |
| Layer name | Currently `image` / `Group …`. Use `Illustration · <Topic>` when you touch it |
| Background | Transparent (or the agreed circular backdrop) on white `#FFFFFF` |

## 6. Do / Don't
| Do | Don't |
|---|---|
| Keep it optimistic and calm | Show needles, blood, sickness or pain |
| Use generic, unbranded medicine packs | Show real drug brands or readable drug names |
| Keep one style across a flow | Mix 3D renders and flat art on neighbouring screens |
| Reuse existing illustrations where the topic matches | Generate new ones without telling the designer |

## 7. Rules for agents
1. **Reuse first.** Clone an existing illustration if the topic matches.
2. If a new one is needed, follow §3, place it per §5 and **flag it** as a draft. The designer owns the final art.
3. Don't use AI image generation for final illustrations unless the designer asks. A placeholder (a rounded shape plus the topic name in the layer name) is fine.
4. Record new illustrations in §2 with their node IDs.

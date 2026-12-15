# 09 · Open Questions

Not decided. **Agents: don't settle these silently.** Ask, or design the most reasonable option and flag it clearly.
When one is answered, move it to `08-decision-log.md` and strike it through here.

| # | Question | Context | Owner |
|---|---|---|---|
| Q-01 | **Product name in the OTP message:** "Luqta" or "Dawa Now"? | The WhatsApp mock says "your Luqta verification code"; everything else says Dawa Now | Lead designer |
| Q-02 | **Auth: Google, phone, or both?** | The welcome ends with *Continue with Google*, but onboarding collects and verifies a mobile number. Is Google the account and the phone a required second step? | Product |
| Q-03 | **Subscriptions?** | In the requirements and the product map as a decision diamond; no design yet | Product |
| Q-04 | **National ID, insurance linking, additional documents** | Required by `21:1260` but not designed. Where do they fit without bloating onboarding, maybe deferred to first prescription order? | Product + design |
| Q-05 | **Arabic / RTL** | The team defined needs in Arabic; the UI is English. Is the app bilingual, Arabic-first or English-only? This affects type (Codec Pro has no Arabic) and mirroring | Product |
| Q-06 | **Primary button colour:** ink `#111111` or brand green `#004133`? | Currently black; step progress and links use green | Lead designer |
| Q-07 | **Step progress colour and count** | Fill is green on some steps and black on others; the step count changed as the flow shrank | Lead designer |
| Q-08 | **Alexandria on welcome CTAs and the WhatsApp mock** | Everything else is Codec Pro. Intentional? | Lead designer |
| Q-09 | **What follows "Yes, I do" on regular medicines?** | Medicine search, condition list, refill schedule? | Design |
| Q-10 | **Delivery coverage rules** | What happens when a pin falls outside the radius? | Product |
| Q-11 | **Error, loading, empty and offline states** | None designed yet (`03` §B9) | Design |
| Q-12 | **Story auto-advance timing** | Does the welcome story auto-advance, and how fast? | Design |
| Q-13 | **Payment methods and VAT** | Product map lists BOK, cards, Apple Pay? and "VAT 15%". Confirm methods and tax display | Product |
| Q-14 | **"Inspection" (تفتيش) as a visible feature** | One of the five needs, with no screen or copy yet. Badges, verified pharmacy marks? | Product + design |
| Q-15 | **Personas / research** | No formal research yet. Validate the chronic-patient and carer assumptions | Product |
| Q-16 | **Components and tokens** | When does the foundation move to a component library and tokens? | Lead designer |
| Q-17 | **Illustration style: one treatment** | The current set mixes a brand logo, soft 3D (location pin with backdrop) and flat gradient (medicines, notifications). Pick flat-plus with or without a circular backdrop (`11` §3) | Lead designer |

- **Outfit vs Codec Pro in MCP-edited text (2026-12-15).** Texts edited through the MCP are Outfit. Should the designer switch them back to Codec Pro and apply fixed line heights (`02` §Line height), so the 6–7 px stack gaps can return to 1–2 px?

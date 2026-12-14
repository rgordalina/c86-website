# DESIGN.md — C.86 Consulting website

Site: www.consulting-86.pt · Bilingual PT / EN (Portuguese is mandatory, never machine-translated).
C.86 Consulting is a Grupo 86 company. It follows the Grupo 86 design system and adds its own ground colour, Douro.

## 1. Direction

- **Solid, not loud.** A senior operator talking to a CEO, not a startup selling hype. Restraint, generous space, few colours.
- **Architectural.** Square corners, clear structure, thin rules. The logo mark is a Roman bridge still standing: foundations, resilience, perseverance.
- **Editorial.** Large serif headlines, calm sans body, numbers set as display figures.
- **One family.** Same number, same gold period, same type as .86 Grupo and R.86. Only the ground colour changes.

Avoid: gradients, glows, shadows, glassmorphism, rounded "SaaS" cards, emoji, stock illustrations, icon grids, purple/blue tech palettes, animated counters, carousels.

## 2. Colour

Ratio: about **60% ground, 30% supporting, 10% gold**. Gold is never a large background.

| Token | Hex | Use |
|---|---|---|
| Douro | `#3A1C24` | C.86 only. Hero, pricing band, contact band, covers. Also headline text on light. |
| Garnet | `#522B35` | C.86 only. Panels and footer on Douro. |
| Garnet rule | `#5E3A44` | 1px dividers on Douro. |
| Linen | `#F4F0E8` | Shared. Page ground. |
| Paper | `#FBF9F4` | Shared. Cards, raised panels, alternate sections. |
| Champagne | `#C2A267` | Shared. Gold on dark only (6.3:1 on Douro). Period, overlines, primary button on dark. |
| Bronze | `#7A5E2F` | Shared. Gold on light: period, overlines, links, thin rules. |
| Hairline | `#D8CFBE` | 1px borders and dividers on light. |

Text on light: headlines `#3A1C24`, body `#5A4549`, captions `#64505A` (all ≥4.5:1 on Linen).
Text on dark: `#EAE3D6` (Travertine), secondary `#D3C4C2`, tertiary `#BBA7A9`.

Rules:
- Never use Champagne on light grounds; use Bronze.
- Never recolour the period in C.86 / .86 / R.86. Always `accent` (Champagne on dark, Bronze on light).
- Group colours for reference only (do not use as C.86 grounds): Cedar `#1C2A24` (Grupo), Midnight Ink `#14171C` (R.86).

## 3. Typography

Google Fonts: Cormorant Garamond 500/600, Jost 400/500.

| Role | Font | Size / line-height | Notes |
|---|---|---|---|
| Hero H1 | Cormorant Garamond 500 | 84px / 1.0 | `text-wrap: balance` |
| Contact H2 | Cormorant Garamond 500 | 64px / 1.05 | |
| Section H2 | Cormorant Garamond 500 | 52px / 1.08 | max-width ~760px |
| Stat figure | Cormorant Garamond 500 | 56px / 1.0 | |
| Step number | Cormorant Garamond 500 | 44px, Bronze | "01", "02" |
| H3 / card title | Cormorant Garamond 600 | 26–28px / 1.2 | |
| Lead paragraph | Jost 400 | 19px / 1.6 | max-width ~600–680px |
| Body | Jost 400 | 16px / 1.6 | |
| Caption | Jost 400 | 14px / 1.5 | |
| Overline | Jost 500 caps | 13px, +0.3em tracking, accent colour | Above every section title |
| Meta label | Jost 500 caps | 13px, +0.12em tracking | e.g. "3 WEEKS · FIXED FEE" |
| Descriptor | Jost 500 caps | 11–12px, +0.42em tracking | "CONSULTING" next to the logo |

Cormorant never below 24px on screen. Scale headlines down on phones (hero ~48px, H2 ~36px).

## 4. Layout and spacing

- Content max-width **1200px**, centred. Desktop gutter **48px**, phone gutter **16–20px**.
- Section padding **96px** vertical (hero/contact 112–120px). Phones: ~64px.
- Spacing scale: 8, 16, 24, 32, 48, 64, 96.
- Left-align everything except a stacked logo.
- Grids use `repeat(auto-fit, minmax(…, 1fr))` so they collapse to one column on phones; flex rows use `flex-wrap`.
- Section rhythm: Linen → Paper (with hairline top/bottom) → Linen → Douro band. Never two Douro bands back to back.

## 5. Components

- **Corners:** 0px everywhere. Inputs only may use 4px.
- **Borders, not shadows:** 1px Hairline on light, 1px Garnet rule on dark.
- **Header:** Linen, hairline bottom. Logo "C.86" (Cormorant 36px, Bronze period) + 1px Bronze vertical rule + "CONSULTING" descriptor. Nav in Jost 15px, Douro. "Contact" is an outlined button. Language switch "PT · EN", current language bold.
- **Primary button (on dark):** Champagne fill, Douro text, Jost 500, padding 16×28.
- **Secondary button (on dark):** 1px Champagne border, Travertine text.
- **Button on light:** 1px Douro border, Douro text.
- **Card:** Paper fill, 1px Hairline, 32px padding, Cormorant 600 title, body in `#5A4549`.
- **Stat:** 1px Bronze top rule, 20px gap, display figure, short caption. Add a source note under the row.
- **Step:** 2px Douro top rule, Bronze number, title, meta label, body.
- **Table:** header row in meta-label style with 1px Douro bottom rule; rows separated by Hairline; week numbers in Cormorant 24px.
- **Footer:** Garnet. The .86 family lockup with companies aligned on the period (gold dots in one column), C.86 highlighted. Legal line: legal name, NIPC, Lisbon, ©.
- **Photo:** square corners, 1px Hairline, 4:5 portrait.
- **Hero art:** Garnet block with a large Champagne "86" cropped at the bottom and a small gold square. Decorative only (`aria-hidden`).

## 6. Content and voice

- Calm, precise, confident. Short sentences, facts over adjectives.
- Lead with the client's problem and money: cash in stock, write-offs, stock-outs.
- Use real figures only, with their source ("achieved as Head of Supply Chain Portugal at Perrigo"). Never publish Perrigo confidential data.
- CTAs are concrete: "Book a 30-minute conversation", not "Get started".
- Do: "Free the cash sitting in your stock." Don't: "Unlock transformative supply chain excellence."
- PT and EN pages mirror each other section by section, with `lang` set correctly.

## 7. Accessibility

- All text meets WCAG AA (4.5:1 body, 3:1 large). Colour pairs above are pre-checked.
- Visible focus: 2px outline in accent colour, 2px offset.
- Tap targets ≥44px. Real `<button>`/`<a>`, semantic headings in order, `scope` on table headers.
- Respect `prefers-reduced-motion`. Motion, if any, is limited to short fades; nothing auto-plays.

## 8. Sections (home page order)

1. Header
2. Hero (Douro): overline, H1, lead, two buttons, 86 art
3. Track record: four stats + source note
4. The problem: H2, lead, four cards
5. How we work (Paper): two steps
6. Health Check: week table + "What you get" panel
7. How we charge (Douro)
8. Founder: photo + career rows
9. Contact (Douro): email, LinkedIn, phone
10. Footer (Garnet)

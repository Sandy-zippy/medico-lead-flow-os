# Medico Construction & Design — Brand Guide

## Logo

- **File**: `logo.svg`
- **SVG fill color**: `#1475BC`
- **Usage rules**:
  - Always use the SVG version for digital assets.
  - Maintain clear space equal to the height of the "M" letterform on all sides.
  - Never stretch, rotate, or recolor the logo outside approved brand colors.
  - On dark backgrounds, use the white version; on light backgrounds, use the blue version.

---

## Colors

| Token | Hex | Usage |
|---|---|---|
| Primary Blue | `#1B75BC` | CTAs, buttons, headings, key UI elements |
| Logo Blue (SVG) | `#1475BC` | Logo fill only |
| Dark Gray | `#404041` | Body text, headings on light backgrounds |
| Light Background | `#F8F9FA` | Page / section backgrounds |
| Light Background Alt | `#F4F4F4` | Card backgrounds, alternating sections |
| White | `#FFFFFF` | Card surfaces, text on dark backgrounds |
| Black | `#000000` | High-contrast text, overlays |
| Accent Light Blue | `#EFF8FF` | Trust badge backgrounds, highlight areas |
| Border Gray | `#D4D4D4` | Default borders, dividers |
| Border Dark Gray | `#C3C3C3` | Stronger borders, input outlines |
| Green Checkmark | `#4CAF50` | Trust checkmarks, success indicators |
| Gold Stars | `#FFC107` | Star ratings, review elements |
| Google Blue | `#4285F4` | Google logo "G" |
| Google Red | `#EA4335` | Google logo "o" |
| Google Yellow | `#FBBC05` | Google logo second "o" |
| Google Green | `#34A853` | Google logo "l" |

---

## Typography

### Font Families
- **Headings**: Montserrat (Google Fonts) — `'Montserrat', sans-serif`
- **Body**: Open Sans (Google Fonts) — `'Open Sans', sans-serif`

### Type Scale

| Class | Font | Weight | Size | Use |
|---|---|---|---|---|
| `.heading-xl` | Montserrat | 800 (ExtraBold) | 3.2rem | Hero headlines |
| `.heading-lg` | Montserrat | 800 (ExtraBold) | 2.4rem | Section headlines |
| `.heading-md` | Montserrat | 700 (Bold) | 1.6rem | Sub-sections, card titles |
| `.heading-sm` | Montserrat | 600 (SemiBold) | 1.2rem | Labels, small headings |
| `.body-text` | Open Sans | 400 (Regular) | 1rem | Paragraphs, descriptions |
| `.body-small` | Open Sans | 400 (Regular) | 0.88rem | Disclaimers, fine print |

### Additional Weights in Use
- Montserrat 500 — UI labels, navigation
- Open Sans 600 — Emphasized body text, badge labels

---

## CTA Button

**Class**: `.cta-pill`

| Property | Value |
|---|---|
| Font | Montserrat 600 |
| Transform | Uppercase |
| Letter spacing | 0.04em |
| Background | `#1B75BC` |
| Text color | `#FFFFFF` |
| Border radius | 50px (full pill) |
| Padding | 16px 40px |
| Hover | Darken to `#155f9a`, lift 1px |

Common CTA labels:
- "CLAIM YOUR FREE DESIGN PACKAGE"
- "GET YOUR FREE CLINIC DESIGN"
- "BOOK A CONSULTATION"
- "LEARN MORE"

---

## Trust Elements

### Google Rating
- **Score**: 5.0
- **Display**: Google "G" icon + "5.0" + 5 gold stars + "Google Rating"
- **Class**: `.google-rating`
- **Star color**: `#FFC107`
- Always shown prominently — it is a key differentiator.

### Trust Line
> "Trusted by 40+ clinics across BC"

Used in hero sections, footers, and badge strips. Pair with green checkmarks (`#4CAF50`).

### Trust Badges
- **Class**: `.trust-badge`
- Light blue background (`#EFF8FF`), blue text (`#1B75BC`), green checkmark prefix.
- Examples:
  - "40+ Clinics Built"
  - "Google 5.0 Rated"
  - "Licensed & Insured"
  - "Free Design Package"

---

## Audience Badge

**Class**: `.audience-badge`

- Label: **"Medical Center Owners"**
- Blue pill (`#1B75BC` bg, white text), uppercase, Montserrat 600.
- Placed above the hero headline to qualify the audience immediately.

---

## Disclaimer Text

> *Offer applies upon moving forward with our construction services.

- Displayed in `.body-small` (Open Sans 400, 0.88rem).
- Italicized. Placed below CTA buttons or offer sections.

---

## Tone of Voice

**Direct. Witty. Conversational. Slightly edgy.**

Medico speaks doctor-to-doctor — no corporate fluff, no generic contractor talk. The voice understands the medical world and isn't afraid to be playful about the pain points of clinic construction.

### Headline Examples (from live ads)

- "Not every contractor speaks 'medicine.'"
- "To every doctor who tried to design their own clinic... You deserve a toast and a better contractor."
- "Opening your first clinic? It can feel like this."
- "A treatment room your patients actually relax in."
- "WE WANT YOU!"

### Tone Guidelines
- **DO**: Use second person ("you / your"). Speak to the doctor's real frustrations. Use humor that lands. Be confident without being arrogant.
- **DO**: Reference the medical world — waiting rooms, treatment rooms, patient flow, compliance.
- **DON'T**: Use jargon-heavy construction lingo. Be generic ("quality craftsmanship" without proof). Be formal or stiff.
- **DON'T**: Oversell — let the 40+ clinics and 5.0 rating do the heavy lifting.

---

## Key Messaging

| Message | Where Used |
|---|---|
| "40+ clinics across BC" | Hero, trust badges, social proof strips |
| "Google 5.0" | Rating component, badges, ad headlines |
| "Free Clinic Design Package" | CTA, hero offers, ad copy |
| "We speak medicine." | Tagline / positioning hook |
| "Not every contractor speaks 'medicine.'" | Primary ad headline |
| "*Offer applies upon moving forward with our construction services." | Disclaimer below offers |

---

## Brand Asset File Paths

| Asset | Path |
|---|---|
| Brand CSS | `/Users/sandy/Downloads/Claude Code/client-data/medico/brand/brand.css` |
| Brand Guide | `/Users/sandy/Downloads/Claude Code/client-data/medico/brand/brand-guide.md` |
| Logo SVG | `/Users/sandy/Downloads/Claude Code/client-data/medico/brand/logo.svg` |
| Client data root | `/Users/sandy/Downloads/Claude Code/client-data/medico/` |

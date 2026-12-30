# Visual identity and components

**Read when:** building any UI. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Objective, colour, type, layout, components
<sub>Source: nexa-verse-frontend-ui-ux-specification.md, lines 1–177</sub>

## The Nexa Verse

### Master Frontend UI/UX Design & Implementation Specification

**Project:** The Nexa Verse Main Website and Connected Platform

**Document type:** Frontend design and implementation blueprint

**Primary objective:** Design a polished, modern, responsive digital experience that communicates the Nexa Verse as an opportunity-enabling ecosystem.

---

## Part 1 — Design Objective

### 1.1 The central design requirement

Design the Nexa Verse as a modern technology brand whose purpose is to connect people to opportunities.

The website must not look like:

- A conventional accommodation agency.
- A generic freelance marketplace.
- A property listing template.
- A basic university portal.
- A generic corporate landing page.

It should look like a coherent technology ecosystem with a clear identity, strong storytelling, practical entry points and a sense of future ambition.

The homepage must introduce the parent identity, the Nexa Verse.

Accommodation, services and marketplace functionality must appear as connected experiences within the wider ecosystem.

The visual design should communicate:

1. Opportunity.
2. Access.
3. Trust.
4. Progress.
5. Connection.
6. Ambition.
7. Practical usefulness.

### 1.2 Design philosophy

The interface should balance two things:

**Human relevance:** Visitors should immediately understand the problems the Nexa Verse wants to solve.

**Technological confidence:** The platform should feel like a credible, well-engineered product rather than an unfinished student project.

Avoid excessive decoration. Use meaningful visual hierarchy, excellent typography, strong spacing, subtle motion and high-quality cards.

The website should be visually impressive without sacrificing usability.

---

## Part 2 — Visual Identity

### 2.1 Core colour direction

The visual identity should be built around black, gold, white and green.

These are the primary brand directions, not rigid limits. The designer may introduce neutral tones, lighter shades, gradients and supporting colours where they improve clarity and usability.

**Suggested starting palette:**

| Role | Suggested colour | Hex |
|---|---|---|
| Primary dark | Deep charcoal / near-black | `#101411` |
| Primary gold | Warm metallic gold | `#D6AC55` |
| Gold highlight | Light champagne gold | `#F1D99B` |
| Primary green | Deep emerald | `#146B4D` |
| Green highlight | Fresh muted green | `#DCEFE5` |
| White | Clean white | `#FFFFFF` |
| Warm background | Soft ivory | `#F8F7F2` |
| Light neutral | Pale grey | `#F0F1EE` |
| Body text | Deep grey | `#353B37` |
| Muted text | Grey-green | `#778078` |
| Borders | Soft neutral | `#E4E7E2` |

The implementation must define colours as reusable design tokens.

**Example semantic tokens:**

- `--color-brand-dark`
- `--color-brand-gold`
- `--color-brand-green`
- `--color-background`
- `--color-surface`
- `--color-text-primary`
- `--color-text-secondary`
- `--color-border`
- `--color-success`
- `--color-warning`
- `--color-danger`

Do not use gold for every button, every heading and every border. Gold should be an accent that communicates value and distinction.

Green should be used for positive actions, progress and success states where appropriate.

Black or deep charcoal should establish authority and contrast.

White and warm neutral surfaces should provide breathing room.

### 2.2 Typography

Use a modern, highly readable typography system.

**Recommended direction:**

- Headings: Manrope, Plus Jakarta Sans or a comparable geometric sans-serif.
- Body: Inter, DM Sans or a comparable highly readable sans-serif.

The selected fonts must load reliably and have sensible fallbacks.

**Typography hierarchy:**

- Large desktop hero headline: approximately 56–76px.
- Mobile hero headline: approximately 36–46px.
- Section headings: approximately 32–44px desktop.
- Card headings: approximately 18–24px.
- Body: approximately 15–18px.
- Labels and metadata: approximately 12–14px.

Use controlled line lengths. Avoid very wide paragraphs.

### 2.3 Layout system

Use a consistent responsive layout.

**Recommended:**

- Maximum main content width: 1200–1320px.
- Desktop side padding: 48–72px.
- Tablet side padding: 28–36px.
- Mobile side padding: 18–22px.
- Section spacing: 80–120px desktop.
- Mobile section spacing: 48–72px.

Cards should use consistent radii, internal spacing, image ratios and typography.

Use a spacing scale instead of arbitrary values.

### 2.4 Component style

**Buttons:**

- Clear hierarchy between primary, secondary and tertiary actions.
- Comfortable touch targets.
- Rounded corners, but not excessively pill-shaped everywhere.
- Distinct hover, focus, active and disabled states.

**Cards:**

- Consistent corner radius.
- Subtle borders and shadows.
- Avoid excessive shadows.
- Clear image, title, description and action hierarchy.

**Forms:**

- Visible labels.
- Helpful descriptions.
- Inline validation.
- Clear error states.
- Loading states.
- Success feedback.

**Navigation:**

- Clean.
- Minimal.
- Consistent across related pages.
- Responsive and accessible.

---

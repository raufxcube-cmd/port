---
name: Editorial Engineering
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#434655'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#737686'
  outline-variant: '#c3c6d7'
  surface-tint: '#0053db'
  primary: '#004ac6'
  on-primary: '#ffffff'
  primary-container: '#2563eb'
  on-primary-container: '#eeefff'
  inverse-primary: '#b4c5ff'
  secondary: '#565e74'
  on-secondary: '#ffffff'
  secondary-container: '#dae2fd'
  on-secondary-container: '#5c647a'
  tertiary: '#005b7c'
  on-tertiary: '#ffffff'
  tertiary-container: '#00759f'
  on-tertiary-container: '#e1f2ff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#003ea8'
  secondary-fixed: '#dae2fd'
  secondary-fixed-dim: '#bec6e0'
  on-secondary-fixed: '#131b2e'
  on-secondary-fixed-variant: '#3f465c'
  tertiary-fixed: '#c4e7ff'
  tertiary-fixed-dim: '#7bd0ff'
  on-tertiary-fixed: '#001e2c'
  on-tertiary-fixed-variant: '#004c69'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-lg:
    fontFamily: Space Grotesk
    fontSize: 56px
    fontWeight: '600'
    lineHeight: 64px
  display-lg-mobile:
    fontFamily: Space Grotesk
    fontSize: 36px
    fontWeight: '600'
    lineHeight: 44px
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Space Grotesk
    fontSize: 26px
    fontWeight: '600'
    lineHeight: 34px
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 32px
  headline-sm:
    fontFamily: Space Grotesk
    fontSize: 20px
    fontWeight: '500'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 20px
  code-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 22px
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 14px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-desktop: 2rem
  margin: 1rem
  margin-tablet: 2rem
  margin-desktop: 4rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

This design system expresses high-craft software engineering through an editorial, typographical lens. It merges the architectural precision of developer tooling with the disciplined restraint of Swiss editorial design. 

The aesthetic is characterized by:
- **Tone:** Authoritative, understated, and intellectually rigorous.
- **Design Style:** Modern Editorial Minimalist. It prioritizes pristine typographic hierarchies, deliberate negative space, and razor-sharp architectural layouts over decorative clutter.
- **Visual Personality:** Purposeful craft. Visual accents are surgical rather than loud; interfaces feel engineered, intentional, and composed.

## Colors

The palette leverages high-contrast architectural tones balanced against an alabaster foundation.

- **Canvas & Surfaces:** Base canvas uses pure `#F8FAFC` (Alabaster Off-White), transitioning to crisp `#FFFFFF` for elevated structural cards and code surfaces.
- **Deep Contrast:** `#0F172A` (Midnight Navy) serves as the primary ink for headlines, high-emphasis anchors, and dark-mode code terminals.
- **Text Tiers:** Body narratives are set in `#334155` (Deep Slate) to ensure high legibility without the harshness of pure black, with secondary metadata in `#64748B` (Muted Slate).
- **Accents:** `#2563EB` (Cobalt Blue) is deployed strictly for active states, semantic interactive cues, and code highlights, supported by `#38BDF8` (Sky) for subtle state changes.
- **Rules & Dividers:** Subtle surface delineation relies on `#E2E8F0` and translucent overlays (`rgba(15, 23, 42, 0.06)`).

## Typography

The typography establishes a dual identity: humanistic technical authority through **Space Grotesk** headlines, effortless long-form reading via **Inter**, and developer authenticity using **JetBrains Mono** for metadata, tech stacks, and inline snippets.

- **Tracking:** Apply `-0.02em` tracking to `display-lg` and `headline-lg` to create a tight, editorial title effect. Apply `+0.04em` tracking to `label-md` and `label-sm` for crisp technical legibility.
- **Punctuation & Accents:** Terminal prompts (`$`, `~/`), commit hashes, and timestamps are strictly rendered in `label-sm` or `code-md`.

## Layout & Spacing

The layout is grounded in a 12-column responsive fluid grid capped at a maximum width of `1200px` for optimal editorial reading lengths.

- **Breakpoints:**
  - Mobile (`< 768px`): 4 columns, `margin: 1rem`, `gutter: 1.5rem`.
  - Tablet (`768px - 1024px`): 8 columns, `margin-tablet: 2rem`, `gutter: 1.5rem`.
  - Desktop (`> 1024px`): 12 columns, `margin-desktop: 4rem`, `gutter-desktop: 2rem`.
- **Vertical Rhythm:** Generous vertical sections separated by `space-xl` scaled dynamically (up to `5rem` on desktop displays) create rhythm and breathing room between projects, career milestones, and written articles.

## Elevation & Depth

Visual hierarchy is maintained primarily via structural borders and subtle ambient diffusion:

- **Flat Architectural Baseline:** Base containers sit directly on `#F8FAFC` bound by a `1px` border of `rgba(15, 23, 42, 0.08)`.
- **Ambient Shadow Lift:** Interactive elements and focus cards lift minimally using a diffuse, cool-tinted shadow: `box-shadow: 0 4px 20px -2px rgba(15, 23, 42, 0.05)`.
- **Terminal & Dark Contrast Overlays:** Dark code blocks and modals use pure `#0F172A` with an ambient glow: `box-shadow: 0 20px 40px -15px rgba(15, 23, 42, 0.2)`.

## Shapes

The geometric framework is soft-edged but firm (`roundedness: 1`), conveying structural integrity rather than playfulness.

- Base inputs, buttons, and chips use a `4px` (`0.25rem`) radius.
- Cards, code viewports, and modal dialogues scale to `8px` (`0.5rem`).
- Avatars, status pings, and filter tags may utilize fully rounded pills (`9999px`) where continuous flow is required.

## Components

### Buttons
- **Primary:** Solid `#0F172A` background, white label, `4px` border radius, `0.5rem 1rem` padding. On hover, transitions cleanly to `#2563EB` with a `0.15s ease-out` timing curve.
- **Secondary / Outline:** Transparent background, `1px solid rgba(15, 23, 42, 0.15)`, `#334155` text. On hover: background becomes `#FFFFFF` with border darkened to `#0F172A`.
- **Ghost:** Transparent background with `#2563EB` text; displays an animated technical underline on hover.

### Chips & Tags
- **Tech Stack Chips:** Crisp monospace labels (`JetBrains Mono`, `11px`), background `#F1F5F9`, border `1px solid #E2E8F0`, text `#334155`.
- **Status Indicator:** Features an active green (`#10B981`) or cobalt pulse badge paired with a muted technical status label (e.g., `AVAILABLE FOR CONTRACT`).

### Input Fields & Forms
- Background `#FFFFFF`, border `1px solid #CBD5E1`, text `#0F172A`.
- **Focus:** Crisp focus ring consisting of a `1px solid #2563EB` boundary and an external `2px` focus halo (`rgba(37, 99, 235, 0.15)`). Monospaced placeholders in `#94A3B8`.

### Project & Content Cards
- Crisp white surfaces (`#FFFFFF`) framed by a hairline border (`1px solid #E2E8F0`).
- **Interactive State:** Border deepens to `#2563EB` on hover with a micro-offset `translateY(-2px)` and ambient elevation. Includes categorical metadata labels set in `JetBrains Mono`.

### Lists & Timeline (Experience)
- Minimalist ruled lists with `1px solid #E2E8F0` dividing items. 
- Left-aligned monospace dates (`JetBrains Mono`) adjacent to bold project/employer titles, creating a crisp tabular alignment.

### Code Snippets & Terminal Blocks
- Deep `#0F172A` background, `#E2E8F0` syntax text, with line numbers in `#475569`. Top bar features an understated macOS-style dot triad or an architectural path breadcrumb (`~/src/projects/portfolio`).
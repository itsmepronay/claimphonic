---
name: "ClaimPhonic Clinical Utility"
description: "Crisp clinical-utility SaaS design system for ClaimPhonic, pairing cool-slate surfaces, 1px hairline borders, calm deep-teal accents, and tabular monospace typography."
---

## Overview

ClaimPhonic is a high-trust, browser-based clinical-utility tool built for healthcare billing, revenue-cycle, and member-services specialists who read alphanumeric BCBS claim numbers over live IVR and representative calls.

The visual direction draws from Linear, Stripe Docs, and modern healthcare operations tools: calm, unhurried, and ultra-legible. Light mode is primary, using cool-slate surfaces, crisp 1px borders, zero heavy drop shadows, and a calm deep-teal primary accent (`#0F766E` / `#115E59`) paired with a muted amber note tint for operational guardrails.

## Colors

The palette is anchored by a calm deep-teal primary (`#005C55` / `#0F766E`) for primary actions, active states, and focus rings, set against cool-slate neutral surfaces (`#F7FAF8` background, `#FFFFFF` elevated cards, `#EBEFED` subtle recessed wells). A muted amber note tint (`note-surface` / `on-note-surface`) supports the non-blocking call disclaimer without alarming the operator.

- **Primary:** Deep teal (`#005C55` / `#0F766E`) for high-trust primary CTAs, active segmented pills, and focus rings.
- **Surfaces:** Cool-slate neutral tiers (`#F7FAF8` canvas, `#FFFFFF` primary cards, `#F1F4F3` / `#EBEFED` code wells and keypad chips) separated by 1px hairline borders (`#D9E5E2` / `#BDC9C6`).
- **Note Tint:** Muted warm amber (`#FEF9EC` surface, `#78350F` text, `#F3E2B3` border) for the operational guardrail callout.

```yaml
colors:
  deep-teal: "#0F766E"
  deep-teal-hover: "#115E59"
  on-deep-teal: "#FFFFFF"
  note-surface: "#FEF9EC"
  on-note-surface: "#78350F"
  note-border: "#F3E2B3"
  light:
    primary: "#005C55"
    on-primary: "#FFFFFF"
    primary-container: "#0F766E"
    on-primary-container: "#FFFFFF"
    secondary: "#466460"
    on-secondary: "#FFFFFF"
    secondary-container: "#E8F3F0"
    on-secondary-container: "#131D1C"
    tertiary: "#7F4025"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#FFEDE7"
    on-tertiary-container: "#552007"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F7FAF8"
    on-background: "#181C1C"
    surface: "#F7FAF8"
    surface-dim: "#D7DBD9"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F1F4F3"
    surface-container: "#EBEFED"
    surface-container-high: "#E5E9E7"
    surface-container-highest: "#E0E3E1"
    on-surface: "#181C1C"
    surface-variant: "#D9E5E2"
    on-surface-variant: "#3E4947"
    outline: "#6E7977"
    outline-variant: "#CBD5D3"
    inverse-surface: "#2D3130"
    inverse-on-surface: "#EEF1F0"
    inverse-primary: "#80D5CB"
```

## Typography

A clean three-role system built for rapid scanning during live phone calls:
- **Archivo** (`headline`): Crisp grotesque sans-serif for the main title and card headings.
- **Lato** (`body`): Humanist sans-serif with open counters for labels, helper text, and bullet points.
- **JetBrains Mono** (`mono`): High-legibility monospace with tabular numerals (`tabular-nums`) and generous letter-spacing for claim inputs, keypad outputs, and inline mapping chips.

```yaml
typography:
  headline-lg:
    fontFamily: "Archivo"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.6px
  headline-lg-mobile:
    fontFamily: "Archivo"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.4px
  headline-sm:
    fontFamily: "Archivo"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Archivo"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: -0.1px
  body-lg:
    fontFamily: "Lato"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Lato"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Lato"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 19px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Lato"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Lato"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Lato"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.4px
  mono-lg:
    fontFamily: "JetBrains Mono"
    fontSize: 22px
    fontWeight: 500
    lineHeight: 32px
    letterSpacing: 0.8px
  mono-md:
    fontFamily: "JetBrains Mono"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: 0.5px
  mono-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.3px
```

## Layout & Spacing

The layout uses a centered single-page container (`max-w-5xl`, `1024px`) with a compact top utility bar, concise hero header, and an asymmetric 2-column desktop split (~65% primary converter card / ~35% reference & guardrails stack) that collapses cleanly into a single column on mobile with the converter card prioritized above the fold. Spacing follows a strict 4px/8px grid.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 24px
```

## Elevation & Depth

Flat clinical-utility layering with **zero heavy drop shadows**. Visual hierarchy is conveyed through crisp 1px hairline borders (`border-light-outline-variant`) and subtle tonal steps between the cool-slate canvas (`#F7FAF8`), pure white primary cards (`#FFFFFF`), and recessed code/reference wells (`#F1F4F3`).

## Shapes

Restrained, precision-tooled radii: `12px` for primary workspace cards, `8px` for inputs, output boxes, and primary buttons, `6px` for inline keypad chips and segmented pills, and `full` for status badges.

```yaml
rounded:
  xs: 4px
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp, immediate, and strictly functional—used only for hover/focus transitions, segmented pill switching, and copy-to-clipboard confirmation states. All transitions honor `prefers-reduced-motion` and animate only `opacity`, `color`, and `transform`.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  feedback-pulse:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Direct, calm, and operational. No marketing fluff or exclamation marks.
- **Capitalisation:** Sentence case for headings, labels, and controls (`Claim number or mixed text`, `Copy phonetics`); uppercase only for the `CLAIMPHONIC` wordmark and state abbreviations (`TX`, `MT`, `NM`).
- **Terminology:** Always use "claim number", "phonetics", and "telephone keypad".
- **Action labels:** Clear verb-first labels (`Convert`, `Copy phonetics`, `Paste`, `Clear`, `Read aloud`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Toggle** → `@components/toggle.html` — `toggle-standard`, `toggle-label`, `toggle-description`

---
name: "Star Celebration Royal Ivory & Burgundy"
description: "Editorial hospitality design system for Star Celebration Banquet Hall combining warm alabaster surfaces, deep burgundy authority, antique gold accents, and classic serif typography."
---

## Overview

Star Celebration — A Royal Banquet Hall is a premier wedding, reception, and celebration venue in Kankarbagh, Patna. The design system conveys warmth, architectural poise, and understated Indian hospitality without loud gradients or artificial neon effects. It pairs a **Crisp Architectural** layout with generous ivory breathing room, structured hairline borders, and real venue photography.

The target audience is families, couples, and corporate event organizers in Patna seeking a trustworthy, spacious, air-conditioned venue with transparent hospitality.

## Colors

The palette uses a warm alabaster ground (`#FCF9F4`) that lets real venue photography and floral decor shine, anchored by a deep royal burgundy (`#4E051A`) for primary actions and headings, and antique gold (`#7B5800` / `#B8860B`) for subtle celebratory accents.

- **Primary (`#4E051A`):** Deep royal burgundy used for primary buttons, active navigation states, and key emphasis.
- **Secondary (`#7B5800`):** Antique gold used for badges, ratings, and subtle architectural rules.
- **Surfaces (`#FCF9F4` / `#F6F3EE` / `#FFFFFF`):** Layered warm ivory tones that separate sections without heavy drop shadows.

```yaml
colors:
  accent: "#B8860B"
  success: "#145131"
  on-success: "#FFFFFF"
  light:
    primary: "#4E051A"
    on-primary: "#FFFFFF"
    primary-container: "#6B1D2F"
    on-primary-container: "#FFECED"
    secondary: "#7B5800"
    on-secondary: "#FFFFFF"
    secondary-container: "#FFEFD7"
    on-secondary-container: "#412D00"
    tertiary: "#002C16"
    on-tertiary: "#FFFFFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    background: "#FCF9F4"
    on-background: "#1C1C19"
    surface: "#FCF9F4"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F6F3EE"
    surface-container: "#F0EDE9"
    surface-container-high: "#EBE8E3"
    on-surface: "#1C1C19"
    surface-variant: "#F7DCDE"
    on-surface-variant: "#544244"
    outline: "#877274"
    outline-variant: "#DAC0C2"
    inverse-surface: "#31302D"
    inverse-on-surface: "#F3F0EB"
  dark:
    primary: "#FFB2BC"
    on-primary: "#5E1326"
    primary-container: "#6B1D2F"
    on-primary-container: "#FFECED"
    secondary: "#F7BD48"
    on-secondary: "#412D00"
    secondary-container: "#BA880F"
    on-secondary-container: "#2F1F00"
    tertiary: "#97D4AA"
    on-tertiary: "#00391E"
    error: "#FFB4AB"
    on-error: "#690005"
    background: "#131411"
    on-background: "#E5E2DD"
    surface: "#131411"
    surface-container-lowest: "#0E0E0C"
    surface-container-low: "#1C1C19"
    surface-container: "#20201D"
    surface-container-high: "#2A2A27"
    on-surface: "#E5E2DD"
    surface-variant: "#544244"
    on-surface-variant: "#DAC0C2"
    outline: "#A28B8D"
    outline-variant: "#544244"
    inverse-surface: "#E5E2DD"
    inverse-on-surface: "#31302D"
```

## Typography

A classic editorial pairing of **Libre Baskerville** for display and section headlines with **Lato** for body copy, navigation, and form controls, and **Spline Sans Mono** for tabular phone numbers and capacity figures.

```yaml
typography:
  display-lg:
    fontFamily: "Libre Baskerville"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 56px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Libre Baskerville"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Libre Baskerville"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Libre Baskerville"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Libre Baskerville"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Lato"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Lato"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Lato"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Lato"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Lato"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Lato"
    fontSize: 15px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0.25px
  label-md:
    fontFamily: "Lato"
    fontSize: 13px
    fontWeight: 700
    lineHeight: 18px
    letterSpacing: 0.4px
  label-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.5px
```

## Layout & Spacing

Desktop layouts use a **Fixed-Max-Width Grid** (`max-w-7xl`, 1280px) with 12 columns and `24px` gutters; tablet (`md:`) collapses to 2-column grids and mobile (`<768px`) stacks cleanly into single-column blocks with `16px` horizontal padding and a collapsible mobile navigation drawer.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on **Tonal layers** (`surface` -> `surface-container-low` -> `surface-container-lowest`) and **Low-contrast outlines** (`1px` `outline-variant` borders) rather than heavy drop shadows. Only interactive dropdowns or mobile drawers use a soft ambient shadow.

## Shapes

**Crisp Architectural** geometry: sharp `4px` (`sm`) and `8px` (`DEFAULT`) radii for buttons, inputs, and photo frames, keeping the presentation editorial and structured.

```yaml
rounded:
  none: 0px
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Motion is calm and responsive. Hover states on buttons and cards transition color and border subtly within `150ms`; mobile menu drawers and inquiry confirmations enter smoothly over `250ms`. Nothing loops or bounces.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Warm, welcoming, clear, and trustworthy. Avoid hyperbolic AI clichés ("Elevate", "Reimagine", "Seamlessly").
- **Capitalisation:** Title Case for headings and navigation links; Sentence case for body copy and form labels.
- **Action labels:** Clear verb phrases such as `Book a Venue Tour`, `Check Date Availability`, `Call +91 82520 22776`, `Message on WhatsApp`.
- **Numbers:** Use Indian phone formatting (`+91 82520 22776`) and clear guest capacity ranges (`100–600 Guests`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`

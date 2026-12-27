---
name: "Kaya Loom Atelier"
description: "An editorial, craft-led design system for tailored Indian and ethnic women's suits, pairing deep plum aubergine and warm brass with sharp architectural framing on pale rose-cream surfaces."
---

## Overview

**Kaya Loom** is an online atelier for women (18+) seeking tailored ethnic and Indian suits—spanning hand-block printed cotton kurta sets, Chanderi silk Anarkalis, and contemporary sharara ensembles. The visual language blends **Editorial Minimalism** with **Architectural Craft**: generous pale rose-cream breathing room, crisp hairline dividers, sharp 2px product frames, and zero heavy drop shadows so the textile photography and fabric provenance lead every view.

## Colors

The palette anchors on a pale rose-cream ground (`#FDF8F8`) paired with deep plum aubergine (`#420D37` / `#5C244E`) for primary actions and warm brass (`#7D5804` / `#B58938`) for secondary highlights, active offer accents, and craft badges.

- **Primary (`#420D37`):** Used for primary CTAs (Add to Bag, Checkout, Apply Coupon) and active navigation states.
- **Secondary / Warm Brass (`#7D5804` / `#B58938`):** Used for editorial accents, discount callouts, and active offer banners.
- **Surface Tiers:** Tonal layering (`surface` -> `surface-container-low` -> `surface-container`) separates sections without drop shadows.

```yaml
colors:
  accent: "#B58938"
  success: "#1F6B3A"
  on-success: "#FFFFFF"
  warning: "#9A5B00"
  on-warning: "#FFFFFF"
  light:
    primary: "#420D37"
    on-primary: "#FFFFFF"
    primary-container: "#5C244E"
    on-primary-container: "#FFD7EE"
    secondary: "#7D5804"
    on-secondary: "#FFFFFF"
    secondary-container: "#FFEED9"
    on-secondary-container: "#422C00"
    tertiary: "#122900"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#224104"
    on-tertiary-container: "#C6EF9F"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FDF8F8"
    on-background: "#1C1B1C"
    surface: "#FDF8F8"
    surface-dim: "#DDD9D9"
    surface-bright: "#FDF8F8"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F7F2F2"
    surface-container: "#F1EDED"
    surface-container-high: "#ECE7E7"
    surface-container-highest: "#E6E1E1"
    on-surface: "#1C1B1C"
    surface-variant: "#F0DDE6"
    on-surface-variant: "#50434A"
    outline: "#82737B"
    outline-variant: "#D4C2CA"
    inverse-surface: "#313030"
    inverse-on-surface: "#F4F0F0"
    inverse-primary: "#FBAFE1"
  dark:
    primary: "#FBAFE1"
    on-primary: "#521B45"
    primary-container: "#5C244E"
    on-primary-container: "#FFD7EE"
    secondary: "#F1BF68"
    on-secondary: "#422C00"
    secondary-container: "#775300"
    on-secondary-container: "#FFEED9"
    tertiary: "#ABD286"
    on-tertiary: "#1A3700"
    tertiary-container: "#224104"
    on-tertiary-container: "#C6EF9F"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#141313"
    on-background: "#E6E1E1"
    surface: "#141313"
    surface-dim: "#141313"
    surface-bright: "#3A3939"
    surface-container-lowest: "#0F0E0E"
    surface-container-low: "#1C1B1C"
    surface-container: "#201F20"
    surface-container-high: "#2B2A2A"
    surface-container-highest: "#363435"
    on-surface: "#E6E1E1"
    surface-variant: "#50434A"
    on-surface-variant: "#D4C2CA"
    outline: "#9C8C95"
    outline-variant: "#50434A"
    inverse-surface: "#E6E1E1"
    inverse-on-surface: "#313030"
    inverse-primary: "#874975"
```

## Typography

A high-contrast editorial pairing: **Gelasio** brings transitional serif poise to display and section headlines, **Commissioner** delivers clean humanist legibility for product titles, filters, and checkout forms, and **Red Hat Mono** grounds coupon codes, SKUs, and tabular pricing.

```yaml
typography:
  display-lg:
    fontFamily: "Gelasio"
    fontSize: 48px
    fontWeight: 500
    lineHeight: 54px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Gelasio"
    fontSize: 32px
    fontWeight: 500
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Gelasio"
    fontSize: 36px
    fontWeight: 500
    lineHeight: 42px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Gelasio"
    fontSize: 26px
    fontWeight: 500
    lineHeight: 32px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Gelasio"
    fontSize: 28px
    fontWeight: 500
    lineHeight: 34px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Gelasio"
    fontSize: 22px
    fontWeight: 500
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Commissioner"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Commissioner"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0.1px
  title-sm:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Commissioner"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0.1px
  body-sm:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.2px
  label-lg:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.2px
  label-md:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.3px
  label-sm:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.4px
  mono-md:
    fontFamily: "Red Hat Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.5px
```

## Layout & Spacing

Desktop layouts use a **12-column fixed-max-width grid** (`max-w-[1280px]` centered) with generous 24px column gutters and 48px–64px vertical section rhythm, collapsing cleanly to 4-column and single-column stacks on smaller viewports. All spacing derives from an **8px base unit** with a 4px half-step for tight inline controls.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  section-lg: 64px
  page-margin: 32px
```

## Elevation & Depth

Hierarchy is expressed through **tonal surface steps** and **1px hairline borders** (`outline-variant`), never drop shadows. Interactive overlays (such as the slide-over shopping bag or quick-size drawer) use crisp 1px borders and a subtle scrim behind them rather than heavy blur or elevation shadows.

## Shapes

Architectural tailoring defines the shape language: product photography frames and cards use a sharp **2px** corner radius (`rounded-sm`), primary and secondary buttons are crisp **0px** (`rounded-none`) rectangles, and status/filter chips use subtle **2px** corners—reinforcing a bespoke atelier aesthetic.

```yaml
rounded:
  none: 0px
  sm: 2px
  DEFAULT: 2px
  md: 4px
  lg: 8px
  full: 9999px
```

## Motion & Micro-interaction

Motion is restrained and tactile. Hovering a suit card reveals a subtle image scale (`1.02`) and quick-size bar without shifting layout; drawers and panels enter with a crisp decelerating curve.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Understated, knowledgeable, and warm—like a personal stylist at an Indian textile atelier. Avoid loud promotional hype ("MEGA BLOWOUT").
- **Capitalisation:** Sentence case for headings, buttons, and navigation labels; uppercase with wide tracking only for small `11px` craft/fabric tags (`CHANDERI SILK`, `HAND BLOCK`).
- **Terminology:** Use "Suit Set", "Kurta Set", "Dupatta", "Tailored Fit", "Shopping Bag", and "Atelier Offer".
- **Button labels:** Action-oriented verb phrases (`Add to Bag`, `Apply Code`, `Save Address`, `Pay ₹8,490`).
- **Numbers & Currency:** Always format prices in Indian Rupees (`₹`) with comma grouping and `tabular-nums` (e.g., `₹7,990`, `Save ₹1,500`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Banner** → `@components/banner.html` — `banner-info`, `banner-with-action`, `banner-dismissible`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`

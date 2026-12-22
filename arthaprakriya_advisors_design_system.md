---
name: "Arthaprakriya Advisors"
description: "Warm editorial-guidance design system pairing deep botanical green and saffron gold with crisp Scotch serif headlines and neo-grotesque body typography."
---

## Overview

Arthaprakriya Advisors is a thoughtful, human-first college admission advisory platform for students and families across South India (Andhra Pradesh, Bengaluru, Chennai). The interface replaces the noise of ad-heavy college portals with calm editorial clarity, immediate interactive feedback, and warm regional trust.

The visual direction blends **Modern Editorial** typography with **Tonal Layering** and crisp micro-interactions. Generous ivory-mint surfaces, deep botanical forest green primary actions, and warm saffron gold highlights create an approachable, credible academic atmosphere.

## Colors

The palette preserves Arthaprakriya's signature botanical forest green (`#184231`) and warm saffron amber (`#FDBA45`), structured with Material-derived tonal surfaces for high legibility and effortless scanning.

- **Primary (`#002B1C` / `#184231`):** Anchors primary CTAs, active navigation indicators, and the regional counsellor showcase.
- **Secondary (`#7F5700` / `#FDBA45`):** Warm saffron gold used sparingly for `NEW` badges, counsellor accents, and key highlights.
- **Surfaces (`#F4FBF5` → `#FFFFFF`):** Soft sage-tinted ivory canvas with crisp white elevated cards and subtle tonal containers (`#EFF5EF`, `#E9F0E9`) to separate sections without heavy borders.

```yaml
colors:
  light:
    primary: "#002B1C"
    on-primary: "#FFFFFF"
    primary-container: "#184231"
    on-primary-container: "#83AE98"
    secondary: "#7F5700"
    on-secondary: "#FFFFFF"
    secondary-container: "#FDBA45"
    on-secondary-container: "#432C00"
    tertiary: "#002C1B"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#00442D"
    on-tertiary-container: "#74B292"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F4FBF5"
    on-background: "#161D19"
    surface: "#F4FBF5"
    surface-dim: "#D5DCD6"
    surface-bright: "#F4FBF5"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#EFF5EF"
    surface-container: "#E9F0E9"
    surface-container-high: "#E3EAE4"
    surface-container-highest: "#DDE4DE"
    on-surface: "#161D19"
    surface-variant: "#DDE4DE"
    on-surface-variant: "#414944"
    outline: "#717973"
    outline-variant: "#C1C8C2"
    inverse-surface: "#2B322E"
    inverse-on-surface: "#ECF2EC"
    inverse-primary: "#A4D0B9"
```

## Typography

A high-contrast editorial pairing: **Bitter** brings warm academic authority to display and section headlines, **Instrument Sans** delivers crisp legibility for navigation, filters, tables, and body copy, and **Source Code Pro** formats step indices, rankings, and contact metrics with `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Bitter"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 58px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Bitter"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Bitter"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 44px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Bitter"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.15px
  headline-md:
    fontFamily: "Bitter"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.15px
  title-lg:
    fontFamily: "Instrument Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 27px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 23px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 19px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.4px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.6px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
```

## Layout & Spacing

Desktop uses a **Fixed-Max-Width Grid** (`max-w-7xl`, 12 columns, `24px` gutters) with generous `64px`–`80px` vertical section rhythm. Mobile (`390px`) collapses multi-column grids to single-column stacks with `16px` page margins and touch-friendly `44px` minimum targets.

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

Hierarchy relies on **Tonal Layering** (`surface` → `surface-container-low` → `surface-container-lowest`) paired with subtle `1px` `outline-variant` hairline borders on interactive cards and tables. Floating overlays (hero callout card, sticky header) use soft, low-opacity tinted shadows rather than heavy drop shadows.

## Shapes

Approachable, structured geometry: `12px`–`16px` radii on cards and tables, `9999px` pill radii on filter chips, badges, and primary/secondary action buttons, and `8px` on compact inputs and icon badges.

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Every interactive control responds immediately (`150ms` `ease-out` on hover/tap/filter switch) using GPU-composited `transform` and `opacity` only—never blocking initial content visibility with hidden scroll-reveal traps. Marquees glide smoothly and pause on hover, and tab/city switches cross-fade cleanly.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  marquee-cycle:
    duration: 28000ms
    delay: 0ms
    timingFunction: linear
```

## Voice & Content Strategy

- **Tone of voice:** Warm, clear, reassuring, and practical—never salesy or cluttered with portals' exam-spam buzzwords.
- **Capitalisation:** Sentence case for headlines, buttons, table cells, and navigation items; uppercase reserved for brief category eyebrows (`label-sm`).
- **Button and action labels:** Action-oriented verb phrases (`Help me find my college`, `Explore colleges`, `Meet our counsellors`, `Chat on WhatsApp`).
- **Numbers:** Use `tabular-nums` for step numbers (`01`–`04`), `500+` student counts, and rankings.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`

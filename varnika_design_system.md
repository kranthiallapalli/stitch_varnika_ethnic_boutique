---
name: "Varnika Heritage Atelier"
description: "Warm ivory, deep maroon, muted rose, and antique gold design system for Varnika, a boutique Indian saree and ethnic wear storefront."
---

## Overview

Varnika is an intimate, trustworthy online home for a traditional Indian saree and ethnic wear boutique. The design prioritizes calm editorial luxury over crowded marketplace density—giving handloom weaves, zari borders, and drape photography generous breathing room on warm ivory surfaces.

The aesthetic blends **Minimalism** with **Editorial Heritage**: crisp typographic hierarchy, restrained antique gold accents, soft muted-rose secondary surfaces, and deep maroon primary actions. Excessive gradients, decorative clutter, and loud promotional badges are strictly avoided.

### Do's and Don'ts
- **Do** give product photography generous aspect ratios (`3:4` or `4:5`) and unobstructed margins.
- **Do** pair `light-surface` (`#FDF9F3`) and `light-surface-container-low` (`#F7F3ED`) with `light-on-surface` (`#1C1C18`) and `light-on-surface-variant` (`#544244`) for clear readability.
- **Do** use `gold-accent` sparingly for subtle hairlines, ratings, and editorial dividers—never as a background for small text.
- **Don't** use gradients, glassmorphism (`backdrop-blur`), neon colors, or marketplace-style discount stickers and countdown timers.
- **Don't** crowd product cards with more than title, weave/category subtitle, and price.

## Colors

The palette pairs a warm handloom ivory canvas (`light-surface`) with a regal deep maroon primary (`light-primary`), muted rose accents (`light-secondary`), and subtle antique gold (`gold-accent`).

```yaml
colors:
  gold-accent: "#B88B4A"
  gold-tint: "#FFEEDC"
  whatsapp: "#1E7D4E"
  on-whatsapp: "#FFFFFF"
  light:
    primary: "#4E051A"
    on-primary: "#FFFFFF"
    primary-container: "#6B1D2F"
    on-primary-container: "#FFECED"
    secondary: "#8B4C55"
    on-secondary: "#FFFFFF"
    secondary-container: "#FEAEB9"
    on-secondary-container: "#531F29"
    tertiary: "#352000"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#513400"
    on-tertiary-container: "#FFEEDC"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FDF9F3"
    on-background: "#1C1C18"
    surface: "#FDF9F3"
    surface-dim: "#DDDAD4"
    surface-bright: "#FDF9F3"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F7F3ED"
    surface-container: "#F1EDE7"
    surface-container-high: "#EBE8E2"
    surface-container-highest: "#E6E2DC"
    on-surface: "#1C1C18"
    surface-variant: "#F7DCDE"
    on-surface-variant: "#544244"
    outline: "#877274"
    outline-variant: "#DAC0C2"
    inverse-surface: "#31302D"
    inverse-on-surface: "#F4F0EA"
    inverse-primary: "#FFB2BC"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#FFB2BC"
    on-primary: "#5E1326"
    primary-container: "#6B1D2F"
    on-primary-container: "#EE8495"
    secondary: "#FFB2BC"
    on-secondary: "#531F29"
    secondary-container: "#6F353F"
    on-secondary-container: "#EEA0AA"
    tertiary: "#F0BE78"
    on-tertiary: "#452B00"
    tertiary-container: "#513400"
    on-tertiary-container: "#CA9C59"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#141310"
    on-background: "#E6E2DC"
    surface: "#141310"
    surface-dim: "#141310"
    surface-bright: "#3A3935"
    surface-container-lowest: "#0F0E0B"
    surface-container-low: "#1C1C18"
    surface-container: "#20201C"
    surface-container-high: "#2B2A26"
    surface-container-highest: "#363531"
    on-surface: "#E6E2DC"
    surface-variant: "#544244"
    on-surface-variant: "#DAC0C2"
    outline: "#A28B8D"
    outline-variant: "#544244"
    inverse-surface: "#E6E2DC"
    inverse-on-surface: "#31302D"
    inverse-primary: "#9A4152"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

**Cormorant** provides editorial grace and classical serif poise for display titles and collection headings. **PT Sans** delivers crisp, warm legibility for product details, fabric notes, and navigation. **Source Code Pro** is reserved for SKU codes and tabular measurements.

```yaml
typography:
  display-lg:
    fontFamily: "Cormorant"
    fontSize: 52px
    fontWeight: 600
    lineHeight: 58px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Cormorant"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.25px
  display-md:
    fontFamily: "Cormorant"
    fontSize: 40px
    fontWeight: 600
    lineHeight: 46px
    letterSpacing: -0.25px
  display-md-mobile:
    fontFamily: "Cormorant"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.2px
  headline-lg:
    fontFamily: "Cormorant"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Cormorant"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Cormorant"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0.1px
  title-md:
    fontFamily: "PT Sans"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0.15px
  body-lg:
    fontFamily: "PT Sans"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 27px
    letterSpacing: 0px
  body-md:
    fontFamily: "PT Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "PT Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "PT Sans"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0.5px
  label-md:
    fontFamily: "PT Sans"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.5px
  label-sm:
    fontFamily: "PT Sans"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 14px
    letterSpacing: 0.6px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop uses a **Fixed-Max-Width Grid** (`max-w-7xl`, 1280px) with generous horizontal padding and 12-column editorial splits. Mobile uses a **Fluid Grid** with 20px page margins and single- or two-column product grids. All spacing follows a strict 4px/8px rhythm.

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

Hierarchy relies on **Tonal Layers** and **Low-contrast Outlines** (`light-outline-variant`) rather than drop shadows. Product photography sits cleanly on `light-surface-container-low` or `light-surface-container-lowest`, with subtle 1px borders used only to frame editorial cards and form inputs.

## Shapes

Corner radii are tailored and restrained—sharp enough to feel like a fine print lookbook, with gentle rounding (`4px`–`8px`) on interactive buttons, inputs, and image frames.

```yaml
rounded:
  none: 0px
  sm: 2px
  DEFAULT: 4px
  md: 8px
  lg: 12px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are unhurried and tactile. Hover states on product cards and buttons use subtle opacity and color transitions without layout-shifting transforms.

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
```

## Voice & Content Strategy

- **Tone of voice:** Warm, knowledgeable, and personal—like a trusted boutique owner guiding a guest through handpicked weaves. Avoid corporate urgency ("BUY NOW!", "LIMITED FLASH SALE!").
- **Capitalisation:** Title Case for primary page headings and collection names; Sentence case for descriptions, fabric notes, and navigation links.
- **Currency & numbers:** Indian Rupees formatted with `₹` and Indian numbering commas (e.g., `₹14,500`), always styled with `tabular-nums`.
- **Action labels:** Clear, inviting verbs such as `Explore Collection`, `Enquire on WhatsApp`, `View Details`, and `Send Message`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`

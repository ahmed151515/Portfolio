---
name: Sys.Ahmed Design System
description: Expert, clean, modern backend portfolio
colors:
  primary: "oklch(0.696 0.149 162.5)"
  primary-hover: "oklch(0.773 0.153 163.2)"
  primary-text: "oklch(0.696 0.149 162.5)"
  primary-ink: "oklch(0.141 0.004 285.8)"
  primary-wash: "oklch(0.210 0.038 162.5)"
  primary-wash-border: "oklch(0.274 0.005 286.0)"
  bg: "oklch(0.141 0.004 285.8)"
  surface: "oklch(0.179 0.006 285.8)"
  surface-elevated: "oklch(0.215 0.006 285.8)"
  surface-border: "oklch(0.274 0.005 286.0)"
  ink: "oklch(0.985 0.000 89.9)"
  muted: "oklch(0.712 0.013 286.1)"
  light-bg: "oklch(0.960 0.008 98.9)"
  light-surface: "oklch(0.982 0.005 95.1)"
  light-surface-alt: "oklch(0.936 0.012 96.4)"
  light-surface-border: "oklch(0.906 0.011 95.2)"
  light-ink: "oklch(0.254 0.009 159.4)"
  light-primary: "oklch(0.511 0.086 186.4)"
  light-primary-hover: "oklch(0.436 0.073 185.7)"
  light-primary-text: "oklch(0.511 0.086 186.4)"
  light-primary-wash: "oklch(0.952 0.013 185.1)"
  light-primary-wash-border: "oklch(0.865 0.032 181.7)"
  light-body: "oklch(0.492 0.012 154.8)"
  light-muted: "oklch(0.492 0.012 154.8)"
typography:
  display:
    fontFamily: '"Archivo", sans-serif'
    fontSize: "clamp(2rem, 5vw, 3.5rem)"
    fontWeight: 700
  hero:
    fontFamily: '"Archivo", sans-serif'
    fontSize: "clamp(3rem, 8vw, 6rem)"
    fontWeight: 700
  body:
    fontFamily: '"Archivo", sans-serif'
    fontSize: "1rem"
    lineHeight: 1.65
  label:
    fontFamily: '"JetBrains Mono", monospace'
    fontSize: "0.875rem"
    fontWeight: 700
    letterSpacing: "0.1em"
rounded:
  sm: "2px"
  md: "4px"
  full: "9999px"
spacing:
  1: "0.25rem"
  2: "0.5rem"
  3: "0.75rem"
  4: "1rem"
  5: "1.25rem"
  6: "1.5rem"
  8: "2rem"
  10: "2.5rem"
  12: "3rem"
  16: "4rem"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "0.75rem 1.5rem"
  button-default:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "0.75rem 1.5rem"
---

# Design System: Sys.Ahmed

## 1. Overview

**Creative North Star: "The Cyber-Engineer"**

This visual system evokes the precision, raw power, and absolute reliability of high-level backend engineering. It leans on a disciplined Carbon & Emerald aesthetic (dark by default, with a high-contrast light mode toggle)—carbon-zinc surfaces, monospace telemetry, and 200 OK emerald accents—to demonstrate technical expertise without generic templates or cartoonish distraction. The layout is disciplined, treating the screen as a terminal interface composed of high-precision structural units.

We explicitly reject cluttered layouts, generic Bootstrap/Tailwind aesthetics, and anything overly playful or un-structured.

**Key Characteristics:**
- **Expert Confidence:** Unapologetic contrast and rigid grid structures.
- **Show, Don't Tell:** Sharp micro-interactions and precision alignments.
- **Clarity Over Clutter:** Absolute minimal distraction; if it's not data, it's black.

## 2. Colors

The portfolio defaults to **Carbon & Emerald** dark mode (`#09090B` / `#111114` / `#10B981`) and pairs with a glare-free **Warm Paper & Forest** light mode (`#F3F2EC` / `#FAF9F5` / `#0F766E`).

### Primary
- **Accent** (oklch(0.696 0.149 162.5) / `#10B981` dark; oklch(0.511 0.086 186.4) / `#0F766E` light): Used for primary CTAs (`#09090B` ink in dark mode, `#FAF9F5` ink in light mode), structural markers, labels, dates, and typing prompt.
- **Accent Soft / Wash** (oklch(0.210 0.038 162.5) dark; oklch(0.952 0.013 185.1) / `#E6F2F0` light): Used for technical tags and badges.

### Neutral
- **Background** (oklch(0.141 0.004 285.8) / `#09090B` dark; oklch(0.960 0.008 98.9) / `#F3F2EC` light): The base background.
- **Card / Surface** (oklch(0.179 0.006 285.8) / `#111114` dark; oklch(0.982 0.005 95.1) / `#FAF9F5` light): Surface backgrounds for structural containers.
- **Border** (oklch(0.274 0.005 286.0) / `#27272A` dark; oklch(0.906 0.011 95.2) / `#E2E0D8` light): Borders mapping out the grid.
- **Primary Ink** (oklch(0.985 0.000 89.9) / `#FAFAFA` dark; oklch(0.254 0.009 159.4) / `#1F2421` light): Primary text and headings.
- **Muted / Body** (oklch(0.712 0.013 286.1) / `#A1A1AA` dark; oklch(0.492 0.012 154.8) / `#5C635E` light): Prose, secondary descriptions, and passive timestamps.

**The One Voice Rule.** The primary accent is used on ≤10% of any given screen. Its rarity gives it clear visual authority.

## 3. Typography

**Display Font:** Archivo (sans-serif)
**Body Font:** Archivo (sans-serif)
**Label/Mono Font:** JetBrains Mono (monospace)

**Character:** Archivo provides brutalist, geometric authority, while JetBrains Mono injects the raw feel of an IDE terminal.

### Hierarchy
- **Hero** (700, clamp(3rem, 8vw, 6rem), 1.05): The unignorable page title.
- **Display** (700, clamp(2rem, 5vw, 3.5rem), 1.2): Primary section headers.
- **Title** (700, clamp(1.5rem, 3vw, 2rem), 1.2): Component and card titles.
- **Body** (400, 1rem, 1.65): Standard prose and descriptions. Max 65ch width.
- **Label** (700, 0.875rem, uppercase, 0.1em spacing): Terminal-style eyebrows and badges.

**The Terminal Rule.** Monospace is strictly reserved for data (dates, code), interactive labels, and terminal-flavor accents. Never for body paragraphs.

## 4. Elevation

Stark flat planes with sharp geometric borders, zero shadow.

### Named Rules
**The Void Rule.** The Z-axis is flat. Depth is conveyed entirely through high-contrast borders separating deep panels from the void background. No box-shadows, ever.

## 5. Components

High-precision structural units, solid and unyielding.

### Buttons
- **Shape:** 2px radius (sharp precision)
- **Primary:** Cyber Warning Red background, stark ink text, 0.75rem 1.5rem padding.
- **Hover / Focus:** Shifts to a brighter Warning Red (oklch(0.75 0.25 25)).
- **Secondary / Ghost / Tertiary (if applicable):** Transparent background with stark border, turning to deep panel on hover.

### Cards / Containers
- **Corner Style:** 2px radius
- **Background:** Deep panel
- **Shadow Strategy:** Zero shadow (Void Rule)
- **Border:** 1px stark border
- **Internal Padding:** 2rem scale

### Inputs / Fields
- **Style:** 1px stark border, transparent background, 2px radius.
- **Focus:** Border turns Cyber Warning Red.

### Navigation
- **Style:** Flat top nav, transparent to pure void background on scroll, stark bottom border.

## 6. Do's and Don'ts

### Do:
- **Do** use strict monochromatic structures with stark borders to define space.
- **Do** employ monospace fonts for technical data, tags, and small utility text.
- **Do** keep animations sharp and purposeful (e.g. blink cursors, stark hover snaps).

### Don't:
- **Don't** use generic Bootstrap/Tailwind templates or overly playful aesthetics.
- **Don't** clutter layouts; maintain empty void space for visual relief.
- **Don't** use drop shadows (box-shadow) or glassmorphism to show elevation.
- **Don't** use border-radius greater than 4px on any structural element.

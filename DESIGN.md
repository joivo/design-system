---
version: "0.4.0"
name: Brutalist Shore
description: >
  High-contrast, monospace-first, border-driven design system.
  Two-axis theming: light/dark + sea/surf.
  Ocean personality lives in the accent color and a blue-black night background.
colors:
  background: "#0c0e13"
  surface: "#0c0e13"
  surface-alt: "#0c0e13"
  text: "#d6dce4"
  text-muted: "#8b95a3"
  primary: "#5eaab5"
  secondary: "#7a9ea8"
  border: "#56606e"
  border-focus: "#5eaab5"
  success: "#4caf7d"
  warning: "#d4a030"
  error: "#cf5555"
  info: "#5a9ec4"
  income: "#4caf7d"
  expense: "#cf5555"
typography:
  h1:
    fontFamily: Mono (platform stack)
    fontSize: 1.75rem
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: -0.02em
  h2:
    fontFamily: Mono (platform stack)
    fontSize: 1.375rem
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: -0.02em
  h3:
    fontFamily: Mono (platform stack)
    fontSize: 1.125rem
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: -0.02em
  body:
    fontFamily: Mono (platform stack)
    fontSize: 15px
    lineHeight: 1.6
    letterSpacing: 0.01em
rounded:
  none: 0px
  sm: 0px
  md: 0px
  lg: 0px
  xl: 0px
spacing:
  xs: 0.25rem
  sm: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  2xl: 2rem
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.background}"
    rounded: "{rounded.none}"
    padding: 12px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.secondary}"
    rounded: "{rounded.none}"
    padding: 12px
  button-danger:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.error}"
    rounded: "{rounded.none}"
    padding: 12px
  input:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
    rounded: "{rounded.none}"
    padding: 8px
  input-focus:
    backgroundColor: "{colors.background}"
    textColor: "{colors.border-focus}"
    rounded: "{rounded.none}"
    padding: 8px
  nav-bracket:
    textColor: "{colors.text-muted}"
    backgroundColor: "{colors.background}"
  separator:
    backgroundColor: "{colors.border}"
    size: 1px
  table-header:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text-muted}"
  status-success:
    backgroundColor: "{colors.success}"
    textColor: "{colors.background}"
  status-warning:
    backgroundColor: "{colors.warning}"
    textColor: "{colors.background}"
  status-info:
    backgroundColor: "{colors.info}"
    textColor: "{colors.background}"
  finance-income:
    backgroundColor: "{colors.income}"
    textColor: "{colors.background}"
  finance-expense:
    backgroundColor: "{colors.expense}"
    textColor: "{colors.background}"
---

## Overview

Brutalist Shore. High-contrast, monospace-first, border-driven.

Two-axis theming: light/dark controls the base palette, surf mode overlays a warm sand accent. Sea is the default: the Deep Sea Terminal teal and blue carry over as accents, and the dark theme keeps its blue-black background. Structure comes from 1px borders, full monospace typography, dense layouts, and wave textures.

## Colors

High contrast as the foundation. Four theme combos via two axes:

- **Dark + Sea (default, Night Dive):** Blue-black (#0c0e13) bg, teal (#5eaab5) accent, cool grey borders.
- **Dark + Surf:** Black bg, warm sand (#d4b483) accent, warm borders. Beach at night.
- **Light + Sea (Day Beach):** White bg, ocean blue (#0077a8) accent, cool grey borders.
- **Light + Surf:** Parchment (#faf6f0) bg, dark sand (#8b6914) accent, warm borders.

Text, muted text, and accent pass WCAG AA (4.5:1) on the background in every combo. Borders reach 3:1, the WCAG minimum for component boundaries. Status colors (success, warning, error, info) remain constant across all combos.

## Motion and focus

- Every animation class honours `prefers-reduced-motion: reduce`. Entrance and looping animations stop and elements keep their final state.
- Keyboard focus draws a 2px `--ds-primary` outline with a 2px offset, from `:focus-visible`, so clicking with the mouse does not show it.

## Typography

Full monospace, no webfont. The system uses the platform monospace stack:

```
'JetBrains Mono', 'Fira Code', ui-monospace, monospace
```

JetBrains Mono leads the stack, so a machine that has it installed renders with it. Everywhere else the platform monospace takes over: SF Mono or Menlo on macOS, Consolas on Windows, DejaVu Sans Mono on Linux. Nothing is fetched over the network, so text paints on the first frame.

- **Body:** 15px, line-height 1.6.
- **Headings:** semibold. h1 at 1.75rem down to h6 at 0.8125rem.
- **Form inputs:** 14px.
- No sans-serif in the system. `ds-mono` utility kept for backward compat (no-op).

## Layout & Spacing

Spacing uses a tight scale for density:
- **xs (0.25rem)** through **2xl (2rem)**
- Container max-width: 1280px, centered with md padding

Border radius is sharp by default: 0px to 8px maximum. No rounded pills, no large radii. TUI elements have straight edges.

## Shapes

Zero corners. All radius tokens are 0. No rounded elements anywhere.

## Components

**Bracket navigation** (`ds-nav-bracket`): Wraps child links in `[LINK]` brackets with hover underline. The primary navigation pattern.

**ASCII waves** (`ds-ascii-waves`): Breathing drift animation using tilde/dot/caret/underscore characters. Six rows at independent speeds, plus optional foam particles. Respects prefers-reduced-motion. The default wave texture.

**Pixel waves** (`ds-pixel-waves`, `ds-pixel-waves-animated`): 8px pixel texture masked into a wave shape, tinted by the accent. For surfaces where text glyphs would compete with content. Respects prefers-reduced-motion.

**Deprecated** (`ds-panel`, `ds-panel-accent`, `ds-glass`, `ds-text-glow`, `ds-crt-glow`, `ds-bioluminescent`, `ds-sans`): still shipped in v0.4.x for existing consumers, removed in v0.5.0. Do not use them in new code.

**Terminal decorators** (`ds-prefix`, `ds-bracket`, `ds-cursor-blink`): TUI-style text prefixes and indicators.

**Interactive** (`ds-kbd`, `ds-row-hover`, `ds-separator`): Keyboard shortcut display, row highlights, divider lines.

**Forms** (`ds-btn`, `ds-input`, `ds-select`, `ds-field`, `ds-table`, `ds-segmented`): Brutalist form elements with zero radius, solid fills, visible borders.

## Do's and Don'ts

**Do:**
- Use `ds-nav-bracket` for navigation links
- Use `ds-separator` and `ds-grid-bordered` for layout structure
- Use `ds-prefix` for terminal-style section headings
- Use semantic color tokens (`--ds-primary`, `--ds-background`) instead of hardcoded hex
- Keep borders at 1px using `--ds-border` token
- Use `data-surf` attribute to toggle warm sand mode

**Don't:**
- Use `rounded-full`, `rounded-2xl`, or any border-radius
- Use gradients, shadows, or backdrop-blur
- Use background color shifts for panel elevation (borders only)
- Use deprecated utilities in new code
- Use `whileHover={{ scale }}` or `whileTap={{ scale }}`
- Hardcode color values (use tokens)
- Use emojis or decorative icons
- Use sans-serif fonts

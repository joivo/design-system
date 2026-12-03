# Brutalist Shore -- Design System v0.4.0

**Date:** 2026-04-23
**Status:** Draft
**Scope:** Design system + personal website only

## Summary

v0.4.0 replaces the "Deep Sea Terminal" visual identity with "Brutalist Shore" -- a high-contrast, monospace-first, border-driven aesthetic inspired by code.storage. The ocean/beach personality shifts from atmospheric backgrounds to accent color choice via a two-axis theme system.

## Revision 2026-11-16

The first draft dropped what made the Deep Sea Terminal recognizable. This revision keeps the brutalist structure and brings those parts back:

- **Sea replaces Neutral as the default accent.** The Deep Sea teal (`#5eaab5`) and blue (`#0077a8`) become the accents. The dark theme keeps the blue-black background (`#0c0e13`) instead of pure black. The black-and-white neutral combo is dropped.
- **Pixel waves stay** as a supported utility next to ASCII waves.
- **Removed utilities become deprecated aliases** (`src/utilities/deprecated.css`) until v0.5.0. finance-app and github-years-comparison use `ds-glass`, `ds-text-glow`, and `ds-crt-glow`, so deleting them in v0.4.0 would break those apps.
- **Surf borders raised to 3:1.** The draft table listed 3.1:1 and 4.2:1, but `#3d3833` on `#000` measures 1.8:1 and `#b5a48a` on `#faf6f0` measures 2.3:1.

## Versioning

- Current HEAD is tagged `v0.3.0`
- This work becomes `v0.4.0`
- Consumers finance-app and github-years-comparison use `file:../design-system` (local symlink) and will break locally; accepted as known trade-off, fix when revisited
- band-splitter has no DS dependency yet
- Only the personal website actively consumes v0.4.0

## Theme Architecture (Two-Axis)

Two independent axes control the visual output:

- **Axis 1 -- Brightness:** `data-theme="dark"` (default) or `data-theme="light"`
- **Axis 2 -- Warmth:** `data-surf` attribute absent (sea, default) or present (sand)

This produces 4 combinations:

| Combination | Background | Text | Muted | Border | Accent |
|---|---|---|---|---|---|
| Dark + Sea (default) | `#0c0e13` | `#d6dce4` | `#8b95a3` | `#56606e` | `#5eaab5` |
| Dark + Surf | `#000000` | `#e0e0e0` | `#8a8580` | `#625a51` | `#d4b483` |
| Light + Sea | `#ffffff` | `#14202c` | `#56636f` | `#8794a0` | `#0077a8` |
| Light + Surf | `#faf6f0` | `#1a1a1a` | `#6b6560` | `#958568` | `#8b6914` |

Additional tokens per combo:

- `--ds-secondary`: lighter variant of accent (used for hover states, secondary actions)
- `--ds-border-focus`: stronger border for focus states (accent color at reduced opacity)
- `--ds-surface` / `--ds-surface-alt`: aliased to `--ds-background` (no panel elevation)
- Status colors (`--ds-success`, `--ds-warning`, `--ds-error`, `--ds-info`): kept as-is across all combos; they serve functional roles independent of theme warmth

### CSS Layering

```
:root                           -> dark-sea (base)
[data-theme="light"]            -> flips base palette
[data-surf]                     -> overlays warm sand on active base
[data-theme="light"][data-surf] -> combines both
```

### Surface Tokens in a Border-Only System

With panels removed, `--ds-surface` and `--ds-surface-alt` become aliases for `--ds-background`. They exist for backward compatibility but hold the same value as background. If a future consumer needs elevated surfaces, they can override these tokens locally.

### Token Names (Stable)

All `--ds-*` token names remain unchanged. Only values change per axis:

- `--ds-background`, `--ds-surface` (= background), `--ds-surface-alt` (= background)
- `--ds-text`, `--ds-text-muted`
- `--ds-primary`, `--ds-secondary`
- `--ds-border`, `--ds-border-focus`
- `--ds-success`, `--ds-warning`, `--ds-error`, `--ds-info`
- `--ds-income`, `--ds-expense` (finance domain)
- `--ds-chart-1` through `--ds-chart-10`
- `--ds-github-contrib-*` (5 levels)

## Typography

- **Full monospace everywhere:** the platform monospace stack for body, headings, UI, navigation
- No webfont is shipped or fetched; JetBrains Mono leads the stack on machines that have it
- Inter removed from the font stack entirely
- No forced `text-transform: uppercase` in DS -- consumers apply as needed
- Heading size scale unchanged: h1=1.75rem, h2=1.5rem, h3=1.25rem, h4=1rem, h5=0.875rem, h6=0.8125rem
- Body: 15px, line-height 1.6, letter-spacing 0.01em
- `ds-mono` utility stays but becomes a no-op (everything is mono)
- `ds-sans` utility removed (no sans-serif in the system)

## Layout and Structure

- **Border-only layout:** 1px solid borders as primary structural element
- No background-shift panels; content sits directly on the page background
- `ds-separator` and `ds-grid-bordered` become the primary layout patterns
- All border-radius tokens set to 0 (`--ds-radius-*: 0px`)
- All shadow tokens set to none (`--ds-shadow-*: none`)

### Removed Utilities

Superseded by the 2026-11-16 revision: every class below except `ds-pixel-waves` ships as a deprecated alias in v0.4.x and is removed in v0.5.0. `ds-pixel-waves` and `ds-pixel-waves-animated` stay supported.

- `ds-panel` -- deleted (was surface bg + border + radius)
- `ds-panel-accent` -- deleted
- `ds-glass` -- deleted (backdrop blur has no place in brutalist aesthetic)
- `ds-pixel-waves` -- deleted (replaced by ds-ascii-waves)
- `ds-pixel-waves-animated` -- deleted
- `ds-text-glow` -- deleted (glow effects removed)
- `ds-crt-glow` -- deleted
- `ds-bioluminescent` -- deleted (glow dot)
- `ds-sans` -- deleted (no sans-serif)

### Kept Utilities (Updated Visually)

- `ds-separator` -- 1px solid, uses `--ds-border`
- `ds-grid-bordered` -- border grid, uses `--ds-border`
- `ds-container` -- centered max-width 1280px
- `ds-bracket` -- wraps content in `[ ]`
- `ds-prefix` -- `> ` prefix in accent color
- `ds-mono` -- kept for backward compat, becomes no-op
- `ds-dot`, `ds-dot-*` -- indicator dots, colors updated
- `ds-kbd` -- keyboard shortcut display
- `ds-row-hover` -- row highlight
- `ds-cursor-blink` -- blinking cursor
- `ds-custom-scrollbar` -- minimal scrollbar

## New Utilities

### `ds-nav-bracket`

Full bracket navigation pattern. Wraps each child link in `[ ]` with separator characters between items. Includes hover behavior (underline or invert).

```html
<nav class="ds-nav-bracket">
  <a href="/writings">WRITINGS</a>
  <a href="/projects">PROJECTS</a>
  <a href="/about">ABOUT</a>
</nav>
<!-- Renders: [WRITINGS] [PROJECTS] [ABOUT] -->
```

### `ds-ascii-waves`

Animated ASCII wave pattern using tilde (~), dot (.), caret (^), and underscore (_) characters. Four rows at different animation speeds/directions create a layered ocean effect.

Behavior: breathing opacity pulse + smooth horizontal drift. Each row has independent timing so they never sync.

- Wave color follows `--ds-primary` (adapts to all 4 theme combos)
- Rows are `width:200%` with container `overflow:hidden` for full-width fill
- Animation: `ease-in-out`, 9-13s per row, seamless loop (start/end at same position and opacity)
- Respects `prefers-reduced-motion`: static at full opacity, no animation

## Form Utilities (Brutalist Redesign)

All existing form class names kept. Visual redesign:

- **`ds-btn`** -- zero border-radius, 1px solid border, no background transitions
  - `ds-btn--primary` -- accent bg, inverted text (not translucent bg like before)
  - `ds-btn--secondary` -- transparent bg, accent border + text
  - `ds-btn--ghost` -- transparent bg, border on hover only
  - `ds-btn--danger` -- error color border + text, transparent bg
  - `ds-btn--icon` -- square, same border treatment
- **`ds-input`** -- zero radius, 1px solid border, stronger focus ring (2px accent)
  - `ds-input--sm` -- compact variant
- **`ds-select`** -- zero radius, custom chevron, 1px border
- **`ds-field`** -- flex column wrapper (unchanged structure)
  - `ds-field__label` -- uppercase monospace label
  - `ds-field__hint` -- muted helper text
- **`ds-table-wrap`** -- 1px border wrapper, no radius
- **`ds-table`** -- full-width, 1px cell borders, sticky header
- **`ds-segmented`** -- zero radius, 1px borders between segments
  - `ds-segmented__btn` -- no radius, accent bg when active

## Animations

### Kept (Updated)

- `animate-ds-fade-in` -- opacity 0->1, 150ms
- `animate-ds-slide-up` -- translateY(8px)->0 + fade, 250ms
- `animate-ds-slide-down` -- translateY(-8px)->0 + fade, 250ms
- `ds-blink` keyframe (cursor)

### Removed

- `ds-scan` keyframe (CRT scan line)
- `ds-wave-drift` keyframe (pixel wave)

### Added

- `ds-breathe-drift-1` through `ds-breathe-drift-4` keyframes (ASCII wave rows)

## Migration Notes

### Website (active consumer)

- Replace `@import "@joivo/design-system"` -- works as-is, new tokens flow through
- Update `@theme inline` mappings in `src/index.css` if using Tailwind
- Remove any `ds-panel`, `ds-glass`, `ds-text-glow` usage
- Add `data-surf` toggle to theme switcher (or default to surf mode)
- Replace pixel wave footer with `ds-ascii-waves`
- Switch body font from Inter to JetBrains Mono

### Other Consumers (not migrated)

- finance-app: stays on `file:../design-system`, will break locally. Fix when revisited.
- github-years-comparison: same situation.
- band-splitter: no DS dependency. Future migration to v0.4.0 as separate effort.

## WCAG Compliance

Text, muted, and accent pass WCAG AA (4.5:1). Borders meet the 3:1 non-text minimum (WCAG 1.4.11). Values computed with the WCAG 2.x relative luminance formula:

| Pairing | Dark-Sea | Dark-Surf | Light-Sea | Light-Surf |
|---|---|---|---|---|
| Text on bg | 14.0:1 | 15.9:1 | 16.5:1 | 16.2:1 |
| Muted on bg | 6.4:1 | 5.7:1 | 6.2:1 | 5.3:1 |
| Accent on bg | 7.3:1 | 10.7:1 | 5.0:1 | 4.7:1 |
| Border on bg | 3.0:1 | 3.1:1 | 3.1:1 | 3.3:1 |

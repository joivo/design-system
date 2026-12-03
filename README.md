# @joivo/design-system

[![CI](https://github.com/joivo/design-system/actions/workflows/ci.yml/badge.svg)](https://github.com/joivo/design-system/actions/workflows/ci.yml)
[![Showcase](https://github.com/joivo/design-system/actions/workflows/pages.yml/badge.svg)](https://joivo.github.io/design-system/)

Framework-agnostic CSS design tokens, utilities, and animations. "Brutalist Shore" visual identity: monospace, 1px borders, zero radius, and the Deep Sea Terminal palette as the default accent.

Pure CSS. No JavaScript runtime. Works with React, Vue, Svelte, plain HTML, or anything that can import a CSS file.

**[Live Showcase](https://joivo.github.io/design-system/)** -- interactive preview of all tokens, utilities, and animations.

## Install

From GitHub:

```bash
npm install github:joivo/design-system
```

Pin to a specific version:

```bash
npm install github:joivo/design-system#v0.4.0
```

Or in `package.json`:

```json
{
  "dependencies": {
    "@joivo/design-system": "github:joivo/design-system"
  }
}
```

## Usage

### Import everything

```css
@import "@joivo/design-system";
```

Or in a JS/TS entry point:

```js
import "@joivo/design-system";
```

### Cherry-pick layers

```css
@import "@joivo/design-system/tokens";
@import "@joivo/design-system/utilities";
@import "@joivo/design-system/animations";
```

### With Tailwind CSS v4

Use `@theme inline` to map DS tokens to Tailwind utility classes:

```css
@import "tailwindcss";
@import "@joivo/design-system";

@theme inline {
  --color-background: var(--ds-background);
  --color-surface: var(--ds-surface);
  --color-primary: var(--ds-primary);
  --color-secondary: var(--ds-secondary);
  --color-text: var(--ds-text);
  --color-muted: var(--ds-text-muted);
  --color-border: var(--ds-border);
  /* ... map any tokens you need */
}
```

This generates `bg-background`, `text-primary`, `border-border` etc. as proper Tailwind v4 utilities. Theme switching works automatically because the `--ds-*` variables change with `[data-theme]`.

### With Tailwind CSS v3 (legacy)

```js
import designSystemPlugin from "@joivo/design-system/tailwind-plugin";

export default {
  plugins: [designSystemPlugin()],
};
```

## Tokens

All tokens are CSS custom properties prefixed with `--ds-`.

### Colors

Values per theme combo. `data-theme="light"` switches brightness; `data-surf` switches the accent from sea to sand.

| Token | Dark + Sea (default) | Dark + Surf | Light + Sea | Light + Surf |
|---|---|---|---|---|
| `--ds-background` | `#0c0e13` | `#000000` | `#ffffff` | `#faf6f0` |
| `--ds-surface`, `--ds-surface-alt` | same as background | same as background | same as background | same as background |
| `--ds-text` | `#d6dce4` | `#e0e0e0` | `#14202c` | `#1a1a1a` |
| `--ds-text-muted` | `#8b95a3` | `#8a8580` | `#56636f` | `#6b6560` |
| `--ds-primary` | `#5eaab5` | `#d4b483` | `#0077a8` | `#8b6914` |
| `--ds-secondary` | `#7a9ea8` | `#b89a6a` | `#005f87` | `#6b5010` |
| `--ds-border` | `#56606e` | `#625a51` | `#8794a0` | `#958568` |
| `--ds-border-focus` | `#5eaab5` | `#d4b483` | `#0077a8` | `#8b6914` |

Status colors (`--ds-success`, `--ds-warning`, `--ds-error`, `--ds-info`), finance colors, the chart palette, and GitHub contribution colors are listed in `src/tokens/colors.css`.

### Spacing

| Token | Value |
|---|---|
| `--ds-spacing-xs` | 0.25rem |
| `--ds-spacing-sm` | 0.5rem |
| `--ds-spacing-md` | 0.75rem |
| `--ds-spacing-lg` | 1rem |
| `--ds-spacing-xl` | 1.5rem |
| `--ds-spacing-2xl` | 2rem |

### Border Radius

All `--ds-radius-*` tokens (`none`, `sm`, `md`, `lg`, `xl`) are `0px`. All `--ds-shadow-*` tokens are `none`.

## Utility Classes

| Class | Description |
|---|---|
| `ds-mono` | Monospace font stack. The system is monospace by default and ships no webfont |
| `ds-prefix` | Terminal-style `> ` prefix |
| `ds-bracket` | Wraps content in `[ ]` |
| `ds-nav-bracket` | Navigation where each link renders as `[LINK]` |
| `ds-dot` | 6px status dot (variants: `-success`, `-warning`, `-error`, `-primary`) |
| `ds-grid-bordered` | Container with bordered children |
| `ds-container` | Centered max-width container |
| `ds-custom-scrollbar` | Minimal 4px scrollbar |
| `ds-separator` | 1px horizontal divider |
| `ds-kbd` | Keyboard shortcut display |
| `ds-row-hover` | Row highlight on hover |
| `ds-cursor-blink` | Blinking cursor `\|` |
| `ds-btn`, `ds-input`, `ds-select`, `ds-field`, `ds-table`, `ds-segmented` | Form, table, and control elements |
| `ds-ascii-waves` | Animated ASCII sea. Children: up to six `.wave` rows and optional `.foam` spans |
| `ds-pixel-waves` | 8px pixel wave texture at element bottom (static) |
| `ds-pixel-waves-animated` | Add to `ds-pixel-waves` for slow horizontal drift |

### Deprecated

Still shipped in v0.4.x so existing consumers keep rendering. Removed in v0.5.0.

| Class | Replacement |
|---|---|
| `ds-panel`, `ds-panel-accent` | Border utilities on the page background |
| `ds-glass` | Solid `var(--ds-background)` |
| `ds-text-glow` | `color: var(--ds-primary)` |
| `ds-crt-glow` | `border: 1px solid var(--ds-border-focus)` |
| `ds-bioluminescent` | `ds-dot ds-dot-primary` |
| `ds-sans` | None; the system is monospace |

## Animations

| Class | Effect |
|---|---|
| `animate-ds-fade-in` | Fade in (150ms) |
| `animate-ds-slide-up` | Slide up + fade in (250ms) |
| `animate-ds-slide-down` | Slide down + fade in (250ms) |

## Themes

Two independent axes on the root element:

```js
document.documentElement.setAttribute('data-theme', 'light'); // brightness: dark (default) or light
document.documentElement.setAttribute('data-surf', '');        // accent: sea (default) or sand
```

## Architecture

See [ADR-001](docs/adr/001-css-pure-framework-agnostic.md) for the decision to adopt a CSS-pure architecture.

## License

[MIT](LICENSE)

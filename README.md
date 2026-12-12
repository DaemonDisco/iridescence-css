# iridescence.css

[![Publish to GitHub Pages](https://github.com/DaemonDisco/iridescence-css/actions/workflows/pages.yml/badge.svg)](https://github.com/DaemonDisco/iridescence-css/actions/workflows/pages.yml)
![License](https://img.shields.io/github/license/DaemonDisco/iridescence-css)
![iridescence.css size](https://img.shields.io/github/size/DaemonDisco/iridescence-css/iridescence.css?label=iridescence.css)

Iridescent effects in plain CSS: text, borders, buttons, focus outlines, color
fringing, backdrops and SVG icons. No JavaScript, no build step, one stylesheet.

I made these for my own site and desktop theme, and pulled them out so anyone can use them.

**[Demo →](https://daemondisco.github.io/iridescence-css/)**

## Using it

Link it from jsDelivr, pinned to a release:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/DaemonDisco/iridescence-css@v0.2.0/iridescence.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/DaemonDisco/iridescence-css@v0.2.0/palettes.css">  <!-- optional -->
```

Or download `iridescence.css` (and `palettes.css`, if you want the palettes) and link your own copies.

Then add a class:

```html
<h1 class="irid-text">Hello</h1>
<div class="irid-border" style="border-radius: 1rem">…</div>
```

The grain variants and the icons need `irid-defs.svg` pasted into the page once.

The backdrops (shimmer, pearl, facet) are layers. Put one first inside a container with
`position: relative` and give the content after it `position: relative` too, so it sits on
top. Or give the container `isolation: isolate` and the backdrop `z-index: -1`, and it stays
behind everything else without touching the content:

```html
<nav style="position: relative; isolation: isolate" class="irid-hover">
  <span class="irid-backdrop irid-grain-fine" style="z-index: -1"></span>
  …
</nav>
```

## Effects

| Class | |
|---|---|
| `.irid-text` | The gradient clipped to the letters. |
| `.irid-border` | A stroke with nothing inside, so it sits over anything. Give it a `border-radius`. |
| `.irid-button` | Pill outline with the colors sliding around it. |
| `.irid-focus` | Faint on hover, full while focused. Needs a `tabindex` or something focusable inside. |
| `.irid-fringe` | Color fringing (chromatic aberration) on hover. SVGs inside get it too. |
| `.irid-backdrop` | Oil-slick shimmer. Put it inside a positioned container. |
| `.irid-pearl` | Mother-of-pearl. |
| `.irid-facet` | Crinkled foil. |
| `svg.irid-icon` | Fills an SVG from one shared gradient; add `.irid-outline` for strokes. |
| `.irid-grain` | Adds grain to text, borders, shimmer and icons. |
| `.irid-grain-fine` | A finer grain for thin shimmer backdrops, like a menu bar, where `.irid-grain` is too coarse to see. |
| `.irid-dots` | A halftone screen over `.irid-backdrop` or `.irid-pearl`, like a holographic sticker. |

## Palettes

By default it uses Catppuccin: Latte in light mode, Mocha in dark. `palettes.css` adds a
few more, each with a light and a dark side that follow the visitor's light/dark mode, so
switching palettes never flips the page from dark to light:

```html
<html data-irid-palette="tokyo-night">
```

`catppuccin`, `dracula`, `gruvbox`, `nord`, `rose-pine`, `tokyo-night`

To pin one side, set `color-scheme` yourself or add `data-irid-scheme="light"` (or `"dark"`).
Nord has no official light theme, so its light side uses Nord's Snow Storm colors.

It works on any element, not just `<html>`. To let visitors pick without JavaScript, add
radio inputs named `irid-palette` (`<input type="radio" name="irid-palette" value="nord">`),
and `irid-scheme` with values `light` and `dark` for the mode. The demo page does this.

Or use your own colors:

```css
:root {
  /* the four colors it shifts between */
  --irid-c1: light-dark(#8839ef, #cba6f7);
  --irid-c2: light-dark(#ea76cb, #f5c2e7);
  --irid-c3: light-dark(#209fb5, #74c7ec);
  --irid-c4: light-dark(#40a02b, #a6e3a1);
  --irid-ink: light-dark(#4c4f69, #cdd6f4);        /* text */
  --irid-base: light-dark(#eff1f5, #1e1e2e);       /* backgrounds for the backdrops */
  --irid-base-deep: light-dark(#dce0e8, #11111b);
  --irid-base-alt: light-dark(#ccd0da, #313244);
}
```

## Knobs

| | Default | |
|---|---|---|
| `--irid-period` | `8s` | How long one color loop takes. |
| `--irid-speed` | `1` | Speed multiplier. |
| `--irid-stroke` | `2px` | Line width for `.irid-border` and `.irid-button`. |

Set them on the element or anything above it. `.irid-paused` (or `--irid-play: paused`) freezes
everything inside it, and `.irid-hover` holds everything inside it still until it's hovered or
has keyboard focus.

## Motion and performance

- It respects reduced motion. A checkbox with `id="motion-toggle"` anywhere on the page
  flips that either way.
- The animation runs at 20fps. The colors drift slowly enough that it looks the same as
  60fps, with a third of the repainting.
- The big ones (shimmer, pearl, facet) repaint their whole area every frame,
  so they cost the most. Text and buttons are cheap. Use the big ones sparingly, or put
  `.irid-hover` on their container so they only move while someone's pointing at them.

## Browser support

Current Chrome, Edge, Firefox and Safari. It uses `@property`, `color-mix()`, trig
functions, `light-dark()` and `:has()`.

## Credits

Palette colors are from
[Catppuccin](https://catppuccin.com/palette),
[Dracula](https://draculatheme.com/spec),
[Gruvbox](https://github.com/morhetz/gruvbox),
[Nord](https://www.nordtheme.com/docs/colors-and-palettes),
[Rosé Pine](https://rosepinetheme.com/palette) and
[Tokyo Night](https://github.com/folke/tokyonight.nvim).

# Liquid Glass — an iOS-style theme for Home Assistant

A translucent, frosted-"liquid glass" theme for Home Assistant, inspired by iOS 26.
Cards float as frosted panes over a warm gradient — soft rounded shapes, a faint
hairline edge, and a soft top-edge specular highlight. Ships with **light and dark
modes** in one theme, a **warm amber/peach** accent, and **self-contained CSS
gradient backgrounds** (no external images — works fully offline, e.g. on a wall tablet).

## Requirements

- [`card-mod`](https://github.com/thomasloven/lovelace-card-mod) (a.k.a. `lovelace-card-mod`),
  installed via HACS. The glass surface is built with `card-mod`'s theme hooks.

## Install

1. Copy `themes/Liquid Glass.yaml` into your Home Assistant config under `themes/`
   (i.e. `<config>/themes/Liquid Glass.yaml`). This requires
   `frontend: themes: !include_dir_merge_named themes` in `configuration.yaml`
   (the default in most setups).
2. Reload themes — **Developer Tools → Actions → `frontend.reload_themes`**
   (no restart needed). "Liquid Glass" then appears under your profile's Theme list.
3. Apply it, either:
   - **Per dashboard view** — edit the dashboard → ⋮ → *Raw configuration editor* →
     add `theme: Liquid Glass` at the view level; or
   - **Globally** — **Profile → Theme → Liquid Glass**.

## Light & dark

It's a single two-mode theme, so it **auto-switches** with your light/dark setting.
Force one from **Profile → Theme** (Auto / Light / Dark):

- **Dark** — smoky warm glass over a deep, lightly colorful gradient.
- **Light** — bright frosted glass over a calm warm-cream gradient, dark text.

## Tuning knobs

All in `themes/Liquid Glass.yaml`, inside each mode's `card-mod-root` block:

| What | Where | Notes |
|------|-------|-------|
| **Blur strength** | `--lg-blur` (default `12px`) | The performance knob. Lower it (`8px` → `6px` → `0`) if an older tablet stutters. `0` keeps tint + border + sheen, drops only the live blur. |
| **Frost / translucency** | `--ha-card-glass-tint` | Higher alpha = more opaque panes; lower = more background bleeds through. |
| **Accent** | `primary-color` / `accent-color` | Warm peach in dark, a deeper warm orange in light for contrast. |
| **Edge highlight** | `--ha-card-glass-inset-shadow`, `--lg-sheen` | The specular bevel + top-edge sheen that make panes read as glass. |

After any edit, reload themes again.

## The one principle that makes it look glassy

Frosted glass only reads as glass when there's **contrast/colour behind it to refract**.
Over a flat near-black background the blur has nothing to work with and cards look flat.
So this theme deliberately puts a **lit, gently colourful gradient** behind the panes and
makes the **panes themselves** translucent (dark-smoke in dark mode, white-frost in light),
so colour bleeds through each pane and the edges catch light.

## Revert

Remove the `theme: Liquid Glass` lines from your views (or switch your profile theme
back), and optionally delete `themes/Liquid Glass.yaml` + reload themes.

## Credits

The glass technique (transparent `ha-card` + a `::before` pseudo-element carrying the
`backdrop-filter` blur, an inset specular bevel, and a tint layer) follows the approach
popularised by the **Frosted Glass** HA themes, re-palette­d here to a self-contained,
two-mode, warm "liquid glass" look. See [`docs/design.md`](docs/design.md) for the
design rationale.

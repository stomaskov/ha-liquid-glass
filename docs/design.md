# Liquid Glass — design notes

## Goal

Give a Home Assistant dashboard an iOS 26 "Liquid Glass" look: translucent frosted-glass
cards floating over a background, soft rounded shapes, a faint hairline border, a soft
top-edge specular highlight — in both light and dark, with a warm amber/peach identity,
and **no external assets** (so it works offline on a wall tablet).

## Key decisions

- **Self-contained CSS gradient backgrounds**, not hosted images — offline-safe and instant.
- **Warm amber/peach** accent (not the usual cool blue): cosier, more "home".
- **Two modes in one theme** (`modes: { dark, light }`) so it auto-switches with the
  user's light/dark setting and can be forced from the profile.
- **Moderate, tunable blur** via a single `--lg-blur` variable — the escape hatch for
  weaker GPUs (older wall tablets). `0` degrades gracefully to tint + border + sheen.
- **Applied per dashboard view** (`theme:` on each view) so it's scoped and fully
  reversible; all the "light layout polish" (semibold headings, pill inputs, 26px radius)
  lives in the theme's global CSS so the dashboard config barely changes.

## The glass technique

Mirrors the proven Frosted Glass approach:

- `ha-card { background: transparent; }` — the card itself carries no fill.
- `ha-card::before` is the glass layer: `position:absolute; inset:0; z-index:-1;`
  `background: var(--ha-card-glass-tint)`, `backdrop-filter: var(--ha-card-backdrop-filter)`,
  and a multi-layer inset `box-shadow` for the specular bevel.
- `ha-card::after` is a thin top-edge sheen line (`--lg-sheen`).
- Exclusions via `:host(...)` for heading/glance cards (no glass), and defensively for
  custom cards that render their own `ha-card` in a separate shadow DOM.

The per-mode values (tint, inset shadow, border, background, text colours) live in each
mode's `card-mod-root`; the structural glass CSS (`card-mod-card`) is shared at the
theme's top level because it only references variables.

## The "make it glassy" lesson

The first cut used a near-black background — and the cards looked **flat**, not glassy,
because `backdrop-filter` blur had nothing bright/varied to refract. Two fixes made it
read as real glass:

1. **A lit, gently colourful gradient behind the panes** (warm glow over a deep base in
   dark; warm glow over cream in light) — contrast for the blur to work on.
2. **Translucent panes** — a *dark* smoke tint in dark mode and a *light* white frost in
   light mode — so colour bleeds through each pane while text stays legible.

In light mode specifically, the glassiness comes mostly from the **panes themselves**
(bright rim highlight + float shadow + translucency + crisp edge), which lets the
background stay calm and uncluttered without the cards looking flat.

## Palette

| | Dark | Light |
|---|---|---|
| Background | warm glow + amber/rose/violet blobs over `#3b302b…#251e1c` | one warm glow over cream `#f9efe6…#dcc6b2` |
| Card tint | `rgba(30,24,22,0.42)` (dark smoke) | `rgba(255,252,249,0.28)` (white frost) |
| Text | warm white `rgba(255,244,235,…)` | warm near-black `rgba(40,30,26,…)` |
| Accent | `rgb(255,178,130)` peach | `rgb(226,116,58)` deeper warm |

## Files

- `themes/Liquid Glass.yaml` — the theme (the only file Home Assistant needs).

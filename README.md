# Arachnid Theme for Kando

Minimalist Spider-Man inspired optical theme for Kando (`engineVersion: 1`, tested against Kando v3.0.1 schema).

Includes an interactive design mockup (`index.html`) and the installable menu theme package (`arachnid/`) with three presets: Obsidian, Crimson, and Chalk.

## Contents

- `arachnid/theme.json5`: Kando theme manifest (`web-ring-layer`, `arrow-layer`, `icon-layer`, `quick-key`, wedge separators, and selection wedges).
- `arachnid/theme.css`: Theme stylesheet with matte circular nodes, hairline web geometry, crimson pointer reticle, submenu underline markers, dashed parent tethers, and `prefers-reduced-motion` support.
- `arachnid/assets/`: `spider-reticle.svg` and `web-ring.svg`.
- `arachnid/presets/`: `Obsidian.json`, `Crimson.json`, and `Chalk.json`.
- `index.html`: Standalone interactive mockup and token reference.

## Install

Copy `arachnid/` into Kando's menu themes directory:

```bash
cp -r arachnid ~/.config/kando/menu-themes/
```

Restart Kando, open Settings, go to Menu Themes, and select **Arachnid**. Choose **Obsidian**, **Crimson**, or **Chalk** under Presets.

Optional: enable **Selection Wedges** in Kando Settings to render the hovered crimson sector arc.

## Preview Mockup

Open `index.html` in a browser to inspect the radial menu, submenu drill-down, marking trail, anatomy states, color contrast values, and token exports.

## Fonts

The theme stylesheet references `Archivo` and `IBM Plex Mono`, falling back to system sans-serif and monospace fonts if not installed locally.

## License

MIT

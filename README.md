# Wallhaven

A deep-indigo Omarchy theme with orchid accents and a light-pink foreground,
generated from a starlit mountain wallpaper.

![Wallhaven preview](preview.webp)

## Install

```bash
omarchy theme install https://github.com/Aashutosh31/omarchy-wallhaven-theme.git
```

Then pick **Wallhaven** in the theme switcher.

## Palette

| Role | Color |
| --- | --- |
| Background | `#0B0924` |
| Accent | `#9070AF` |
| Foreground | `#FDC1D5` |
| Bar text | `#F0A0FA` |
| Muted | `#66666C` |

## What's inside

- `colors.toml` — the palette every themed app reads
- `shell.toml` — bar, popup, menu, lock and image-picker tokens
- `btop.theme` — resource monitor skin
- `icons.theme` — icon theme selection
- `backgrounds/wallhaven.png` — the theme wallpaper
- `preview.webp` — switcher thumbnail

Terminal configs and Lua files are intentionally not shipped: Omarchy generates
them from `colors.toml` and ignores them for themes installed from a git repo.

## Compatibility

Built for Omarchy 4.x (Quattro, tested on 4.5/4.6). The palette and base theme
were generated with [Aether](https://github.com/omacom/aether) 4.33.

## Credits

- Background: a reworked version of artwork by **rmradev**, collected from [michaelScopic/Wallpapers](https://github.com/michaelScopic/Wallpapers) — see [CREDITS.md](CREDITS.md).
- Theme generation: [Aether](https://github.com/omacom/aether).

## License

Theme files are MIT licensed. The wallpaper remains the property of its
original author; see [CREDITS.md](CREDITS.md).

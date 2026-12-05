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
| Accent | `#C65CE6` |
| Foreground | `#FDC1D5` |
| Bar text | `#F0A0FA` |
| Muted | `#66666C` |

The named hues are drawn from the artwork as well — the magenta ridges, the
waterfall blues, and the warm lantern lights — so apps that colour-code by role
(Folio's file kinds, terminal ANSI, btop) read as a combination of colours
rather than one flat tone.

## What's inside

- `colors.toml` — the palette every themed app reads
- `shell.toml` — bar, popup, menu, lock and image-picker tokens
- `btop.theme` — resource monitor skin
- `icons.theme` — icon theme selection
- `backgrounds/` — four wallpapers: the original Wallhaven artwork plus three original AI-generated scenes
- `preview.webp` — switcher thumbnail

Terminal configs and Lua files are intentionally not shipped: Omarchy generates
them from `colors.toml` and ignores them for themes installed from a git repo.

## Compatibility

Built for Omarchy 4.x (Quattro, tested on 4.5/4.6). The palette and base theme
were generated with [Aether](https://github.com/omacom/aether) 4.33.

## Credits

- `wallhaven.png` — a reworked version of artwork by **rmradev**, collected from [michaelScopic/Wallpapers](https://github.com/michaelScopic/Wallpapers).
- The other three backgrounds are original AI-generated artwork by Aashutosh31.
- Theme generation: [Aether](https://github.com/omacom/aether).

## License

Theme files and the three AI-generated backgrounds are MIT licensed.
`wallhaven.png` remains the property of its original author; see
[CREDITS.md](CREDITS.md).

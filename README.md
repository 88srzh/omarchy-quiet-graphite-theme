# Quiet Graphite

A minimalist dark theme for Omarchy, designed for people with astigmatism and tuned for OLED screens.

![Quiet Graphite preview](preview.png)

## Why this palette

Astigmatism often makes bright text bloom, halo, or double — especially saturated blues and purples — and pure black OLED screens add pixel smearing around light glyphs. Quiet Graphite is built to soften all three:

- **Near-black graphite background, not pure `#000000`.** `background` is `#0d0f10`. On OLED panels it looks like deep black while keeping pixels from switching fully on and off, which reduces motion smearing and trailing around text. Subtle background steps (`#060707` darker, `#090a0b` dark, `#1a1d1f` lighter surfaces) keep panels distinguishable without bright borders.
- **Warm off-white body text instead of pure white.** `foreground` is `#cbc8c0` at **11.5:1** contrast against the background — crisp and legible, without the harsh glare of `#ffffff` on black that increases halation.
- **Varied, muted accents.** Dusty rose accent `#d98fa8` (**7.7:1**) for window borders and highlights, with clearly separated terminal hues: coral, amber, apricot, sage, turquoise, periwinkle, and orchid. The palette is more colorful while retaining softened tones instead of saturated electric blue and violet.
- **No neon bright variants.** The `bright_*` terminal colors are only slightly lighter pastels, not fluorescent greens or yellows, so git output, prompts, and warnings stay calm.

| Key | Value | Contrast on `#0d0f10` |
| --- | --- | --- |
| `background` | `#0d0f10` | — |
| `foreground` | `#cbc8c0` | 11.5:1 |
| `accent` | `#d98fa8` | 7.7:1 |
| ANSI colors (`red`–`brown`) | muted pastels | 6.2–9.1:1 |

The base palette is defined in `colors.toml`; Omarchy generates terminal, shell, Neovim, browser, and desktop colors from it, while btop and Obsidian use the included `btop.theme` and `obsidian.css`.

### Obsidian

`obsidian.css` overrides Omarchy's default Obsidian stylesheet with graphite form fields, dropdowns, buttons, softer borders, and readable accent buttons. Note that marketplace installs (`omarchy theme install quiet-graphite`) currently fetch only `colors.toml`, backgrounds, `preview.png`, `README.md`, and `LICENSE`; to use `obsidian.css` directly, install from the repository URL or copy `obsidian.css` over `<vault>/.obsidian/themes/Omarchy/theme.css`.

In Obsidian's **Settings → Appearance**, set **Base color scheme** to **Dark** (stored in `.obsidian/appearance.json` as `"theme": "obsidian"`, not `"dark"`). With a light base scheme, Obsidian leaves native dropdowns and buttons on light-mode variables.

## Install

```sh
omarchy theme install https://github.com/88srzh/omarchy-quiet-graphite-theme
```

Or open **Super + Space → Install → Style → Theme** and paste the repository URL. The theme appears as **Quiet Graphite** (`quiet-graphite`).

## Wallpapers

The two bundled backgrounds pair soft dawn clouds with rose-lit mountains. Sources and creators from Wallhaven are listed below:

| File | Creator | Source | Notes |
| --- | --- | --- | --- |
| `1-dawn-sky.jpg` | cloudclouded | [Wallhaven](https://wallhaven.cc/w/396r63) | Resized |
| `2-rose-mountains.jpg` | thedrexter | [Wallhaven](https://wallhaven.cc/w/6l5g6w) | Resized and slightly darkened |

## License

The theme palette and configuration files are released under the MIT license (see `LICENSE`). Third-party wallpapers are not covered by that MIT license; rights and attribution belong to their respective creators, with source links above.

# Quiet Graphite

A minimalist dark theme for Omarchy, designed for people with astigmatism and tuned for OLED screens.

![Quiet Graphite preview](preview.png)

## Why this palette

Astigmatism often makes bright text bloom, halo, or double — especially saturated blues and purples — and pure black OLED screens add pixel smearing around light glyphs. Quiet Graphite is built to soften all three:

- **Near-black graphite background, not pure `#000000`.** `background` is `#0d0f10`. On OLED panels it looks like deep black while keeping pixels from switching fully on and off, which reduces motion smearing and trailing around text. Subtle background steps (`#060707` darker, `#090a0b` dark, `#1a1d1f` lighter surfaces) keep panels distinguishable without bright borders.
- **Warm off-white body text instead of pure white.** `foreground` is `#cbc8c0` at **11.5:1** contrast against the background — crisp and legible, without the harsh glare of `#ffffff` on black that increases halation.
- **Desaturated, low-arousal accents.** Sage-grey accent `#a3b8b0` (**9.2:1**) for window borders and highlights, and muted dusty tones for terminal colors: soft rose, sand, sage, sea glass, slate blue, and dusty mauve. Saturated electric blue and violet — the wavelengths that produce the strongest chromatic halos — are deliberately avoided; even `blue` is a greyed slate tone.
- **No neon bright variants.** The `bright_*` terminal colors are only slightly lighter pastels, not fluorescent greens or yellows, so git output, prompts, and warnings stay calm.

| Key | Value | Contrast on `#0d0f10` |
| --- | --- | --- |
| `background` | `#0d0f10` | — |
| `foreground` | `#cbc8c0` | 11.5:1 |
| `accent` | `#a3b8b0` | 9.2:1 |
| ANSI colors (`red`–`brown`) | muted pastels | 5.5–9.7:1 |

All colors are defined in `colors.toml`; Omarchy generates terminal, shell, Neovim, btop, browser, and desktop colors from it.

## Install

```sh
omarchy theme install https://github.com/88srzh/omarchy-quiet-graphite-theme
```

Or open **Super + Space → Install → Style → Theme** and paste the repository URL. The theme appears as **Quiet Graphite** (`quiet-graphite`).

## Wallpapers

The four bundled backgrounds are dark, low-clutter abstract waves and a single moon — all released under **CC0 1.0** (public domain dedication), free to use, modify, and redistribute. Sources from StockSnap (all StockSnap photos are [CC0](https://stocksnap.io/license)), license verified on each source page:

| File | Author | Source | License | Notes |
| --- | --- | --- | --- | --- |
| `1-silk-waves.jpg` | HD Wallpapers | [StockSnap](https://stocksnap.io/photo/abstract-waves-VY9XAHGT90) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) | Original photo |
| `2-crescent-moon.jpg` | Stephen Rahn | [StockSnap](https://stocksnap.io/photo/moon-night-UDK98JMUAI) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) | Original photo |
| `3-silk-ribbon.jpg` | HD Wallpapers | [StockSnap](https://stocksnap.io/photo/abstract-wavy-UOTSJVB9HM) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) | Converted to grayscale and darkened |
| `4-dark-folds.jpg` | Altered Reality | [StockSnap](https://stocksnap.io/photo/abstract-swirl-H9LW4LDBK2) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) | Converted to grayscale and highlights softened |

## License

The theme palette and configuration files are released under the MIT license (see `LICENSE`). The wallpapers are public domain under CC0 1.0 as noted above.

# Zils brand kit

Logos, colors and type for anyone writing about or building with [Zils](https://zils.ai).

## Logo

The logo is the word **Zils** set in Grenze Gotisch Semibold. Always write it as "Zils", never "ZILS" or "zils".

| File | Use on |
|---|---|
| [`zils-wordmark-cobalt`](logo/zils-wordmark-cobalt.svg) ([PNG](logo/zils-wordmark-cobalt.png)) | light backgrounds (primary logo, `#4338ca`) |
| [`zils-wordmark-black`](logo/zils-wordmark-black.svg) ([PNG](logo/zils-wordmark-black.png)) | monochrome light backgrounds and print |
| [`zils-wordmark-white`](logo/zils-wordmark-white.svg) ([PNG](logo/zils-wordmark-white.png)) | photos and dark backgrounds |
| [`zils-wordmark-periwinkle`](logo/zils-wordmark-periwinkle.svg) ([PNG](logo/zils-wordmark-periwinkle.png)) | dark backgrounds (secondary tint) |
| [`zils-wordmark-purple`](logo/zils-wordmark-purple.svg) ([PNG](logo/zils-wordmark-purple.png)) | legacy purple (`#4b44c8`), kept for compatibility |
| [`zils-icon`](logo/zils-icon.svg) ([PNG](logo/zils-icon.png)) | avatars, favicons, app icons |

Use the SVG files when you can. The PNGs are 2048 px wide (icon: 512 px) with transparent backgrounds.

Leave clear space around the logo at least the height of the "i" dot. Don't stretch, recolor, outline, rotate or add effects to it.

## Colors

Zils uses the **Calibration Ledger** palette: stark white paper, warm ledger grey, crisp black ink, and a single cobalt accent.

| Name | Hex | Use |
|---|---|---|
| Paper | `#ffffff` | primary background, cards, table rows |
| Ledger | `#f5f5f3` | secondary surface, table headers, callouts, footer |
| Ink | `#0a0a0c` | headings, primary text, strong rules, primary buttons |
| Slate | `#52525b` | body copy, secondary text, nav links |
| Muted | `#71717a` | mono metadata and footnotes on white paper |
| Rule | `#e4e4e7` | 1 px hairline dividers and table borders |
| Zils cobalt | `#4338ca` | primary logo, active indicator, hover on ink actions, data accent |
| Cobalt soft | `#eef2ff` | soft cobalt tint for badges and highlighted cells |
| Flag | `#9a3412` | audit flags, drift warnings, contrast series |
| Flag soft | `#ffedd5` | soft amber wash behind audit flags |

## Type

| Role | Font |
|---|---|
| Logo only | [Grenze Gotisch](https://fonts.google.com/specimen/Grenze+Gotisch) Semibold (600) |
| Headings and body | [Inter](https://fonts.google.com/specimen/Inter) (headings Semibold 600–650, body Regular/Medium 400–500) |
| Data, code and metrics | [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono), tabular numerals |

All three fonts are free on Google Fonts.

## Building an interface

[`SYSTEM.md`](SYSTEM.md) describes how Zils interfaces look: the Calibration Ledger surfaces, color roles, type scale, sharp rectilinear geometry, components and motion. [`tokens/tokens.css`](tokens/tokens.css) and [`tokens/tokens.json`](tokens/tokens.json) hold the exact values. Coding agents should start with [`AGENTS.md`](AGENTS.md).

## License

The logo is a trademark of Zils. You may use these files to refer to Zils, for example in articles, integrations or partner pages. Don't use them in a way that suggests Zils endorses you without permission.

The wordmark is drawn from Grenze Gotisch by Omnibus-Type, licensed under the [SIL Open Font License 1.1](logo/OFL.txt).

Questions: [zils.ai/contact](https://zils.ai/contact)

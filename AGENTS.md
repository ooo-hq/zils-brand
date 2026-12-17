# Zils brand: instructions for agents

This repository is the source of truth for how Zils looks: logos, colors, type and the Calibration Ledger interface system (adopted 16 December 2026 on zils.ai). Read it before building or restyling anything Zils-branded: a page, dashboard, benchmark, deck, diagram, email or social image.

## Read first

1. [`SYSTEM.md`](SYSTEM.md): surfaces, color roles, type scale, sharp rectilinear geometry, components and motion.
2. [`tokens/tokens.css`](tokens/tokens.css): copy these variables instead of retyping hex values. [`tokens/tokens.json`](tokens/tokens.json) has the same values for non-CSS tools.
3. [`README.md`](README.md): logo files and usage, for people outside Zils.

## Rules

- **Name:** write "Zils". Never "ZILS" or "zils", including in page titles, alt text and labels. Never uppercase the wordmark.
- **Logo:** use the SVGs in `logo/` (`zils-wordmark-cobalt` on light, `zils-wordmark-white` on photos or dark surfaces, `zils-wordmark-black` for monochrome print). Don't retype the name in another gothic font, recolor, stretch or add effects.
- **Palette:** stark light Calibration Ledger (`#ffffff` paper, `#f5f5f3` ledger, `#0a0a0c` ink, `#4338ca` Zils cobalt, `#9a3412` audit flag). Do not introduce dark-mode toggles, orange/purple gradients, or rainbow chart palettes.
- **Type:** Inter for headings (Semibold 600–650, tight tracking) and body (400–500, sentence case). IBM Plex Mono for numbers, code, timestamps and metadata with tabular figures. Don't force all-caps onto navigation, buttons, or table headers.
- **Structure & geometry:** `1280px` max width, `2px` ink dividers between major sections, `1px` ink frames for specimens and stages, `1px` `#e4e4e7` hairline rules inside tables. Sharp `0px` corners everywhere — no rounded SaaS cards, no drop shadows.
- **Hierarchy:** lead with the claim or metric in ink, keep explanatory prose quiet in slate (`#52525b`), and tuck long methodology notes into `<details>` blocks.
- **Data:** anything labeled live must be live. Don't present sample numbers as real, and always state scope and exclusions alongside counts.
- **Motion:** subtle `140ms`–`220ms` interaction transitions only; respect `prefers-reduced-motion`.

## Before you finish

- Screenshot desktop (`1440px`) and mobile (`390px`) widths. Check that nothing scrolls sideways or clips.
- Check text contrast: body, labels, badges and accent text must reach WCAG AA on their surface (use `--zils-slate` `#52525b` for small text on `--zils-ledger` `#f5f5f3`).
- Search your output for "zils" and "ZILS" outside code identifiers and URLs.

## Keeping this repository current

zils.ai is the live implementation (`ooo-hq/zils-web`, `components/redesign/redesign.module.css` and `components/console-shell.module.css`). When the site's palette, type or components change, update `tokens/`, `SYSTEM.md` and the README tables in the same change, and note the date in the commit message.

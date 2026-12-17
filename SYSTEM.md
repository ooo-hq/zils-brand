# Zils design system

How Zils interfaces look and read. The values come from zils.ai (`ooo-hq/zils-web`, `components/redesign/redesign.module.css` and `components/console-shell.module.css`, 16 December 2026 Calibration Ledger redesign). Use [`tokens/tokens.css`](tokens/tokens.css) or [`tokens/tokens.json`](tokens/tokens.json) for the exact values.

## Feel

A stark black-and-white technical ledger with one cobalt accent. Printed calibration sheets and audit logs rather than dark dashboards or soft SaaS cards. Pages show measured evidence, real inputs, and explicit scopes rather than marketing slogans.

Avoid:

- Rounded SaaS cards, soft drop shadows, glass pills, or gradient background washes.
- Dark-first neon or synthwave aesthetics. Public Zils pages and the signed-in console use the light Calibration Ledger palette.
- Forced all-caps UI chrome on navigation, buttons, or table headings. Use plain sentence case.
- Fake data presented as live. Anything labeled live must be live, and every table states its exact scope and exclusions.

## Surfaces and structure

Two light surfaces separated by crisp rules and zero corner radius:

- **Paper** (`#ffffff`): primary page background, cards, table rows, and interactive editors.
- **Ledger** (`#f5f5f3`): warm neutral surface for table headers, secondary panes, callouts, the console sidebar, and the footer.
- **Max width:** `1280px` centered, with horizontal padding `clamp(20px, 4vw, 48px)`.
- **Major sections** open with a `2 px` ink divider (`--zils-rule-strong`) and generous vertical padding (`clamp(56px, 6.5vw, 92px)`).
- **Frames and cells** use `1 px` ink borders (`#0a0a0c`) for primary specimens, diagrams, and interactive stages, and `1 px` hairline rules (`#e4e4e7`) inside tables and lists.
- **Sharp corners (`0px` radius)** on buttons, inputs, tables, badges, and panels.

## Color

| Token | Hex | Use |
|---|---|---|
| paper | `#ffffff` | page background, primary surfaces, table rows |
| ledger | `#f5f5f3` | warm neutral surface: table headers, secondary panes, callouts, footer |
| ink | `#0a0a0c` | headings, primary text, strong rules, solid primary buttons, active tabs |
| slate | `#52525b` | body copy, secondary text, inactive nav links |
| muted | `#71717a` | mono metadata, footnotes, subtle captions on white paper |
| rule | `#e4e4e7` | 1 px hairline dividers, row rules, input borders |
| rule-strong | `#0a0a0c` | 2 px section rules, 1 px boxed frames, table top/bottom rules |
| cobalt | `#4338ca` | wordmark, active nav underline, hover on ink buttons, focus rings, text selection, Zils bars and badges |
| cobalt-soft | `#eef2ff` | soft cobalt fill for Zils badges, active rows, and hatched split bars |
| flag | `#9a3412` | audit flags, drift warnings, superseding/destructive badges, contrast chart series |
| flag-soft | `#ffedd5` | soft amber wash behind audit flags and warnings |
| danger | `#b91c1c` | destructive actions and error states |
| danger-soft | `#fef2f2` | soft danger wash |

Use `--zils-slate` (`#52525b`) rather than `--zils-muted` (`#71717a`) for small body or label text placed on `--zils-ledger` (`#f5f5f3`) so contrast stays comfortably above WCAG AA (7.1:1).

Text selection uses `--zils-cobalt` (`#4338ca`) with white text. Keyboard focus uses a `2 px solid #4338ca` outline with a `2 px`–`3 px` offset.

## Type

| Role | Font |
|---|---|
| Logo | Grenze Gotisch Semibold (600), the wordmark only. Use the SVGs in [`logo/`](logo/). |
| Headings | Inter Semibold (600–650), tight tracking (`-0.035em` to `-0.04em`), sentence case |
| Body & UI | Inter Regular / Medium (400–500), `16px` base, `1.55` line-height, sentence case |
| Data, code, metadata | IBM Plex Mono (400–600), tabular figures (`font-variant-numeric: tabular-nums`) |

Display scale:

- Hero H1: `clamp(38px, 4.4vw, 62px)`, weight `650`, line-height `1.03`, tracking `-0.04em`, `text-wrap: balance`.
- Subpage H1: `clamp(36px, 4.2vw, 58px)`, weight `650`, line-height `1.03`, tracking `-0.04em`.
- Section H2: `clamp(30px, 3.2vw, 44px)`, weight `630`, line-height `1.08`, tracking `-0.035em`.
- Card / subsection H3: `18px`–`21px`, weight `600`–`620`, tracking `-0.02em`.
- Lead paragraph: `clamp(17px, 1.35vw, 19.5px)`, line-height `1.52`–`1.55`, color `--zils-slate`.

Write the name as **Zils** in text, never "ZILS" or "zils". The wordmark must never be uppercased by an inherited style.

## Hierarchy and voice

- Lead with the claim or measurement in `--zils-ink`, followed by one clear explanatory sentence in `--zils-slate`.
- Put detailed methods, exclusions, and caveats in collapsible `<details>` rows or structured notes directly below the evidence.
- Keep labels, buttons, and table headers in sentence case. Do not add decorative eyebrow labels above every heading.

## Components

- **Header:** sticky, `72px` high, `rgba(255, 255, 255, 0.94)` with `8px` blur and a `1px solid var(--zils-rule)` bottom border. Left: `32px` cobalt `Zils` wordmark + inline sentence-case nav links (`14.5px`, weight `500`, active link gets `2px` cobalt bottom border). Right: subtle secondary links and one solid ink CTA button (`#0a0a0c`, hovering to `#4338ca`). Below `780px`–`900px`, nav collapses into a clean disclosure menu.
- **Buttons:** primary is solid ink (`#0a0a0c`) with white text, transitioning to cobalt (`#4338ca`) on hover. Secondary is white paper with a `1px solid #0a0a0c` border, hovering to `#f5f5f3`. Zero border radius.
- **Segmented controls & tabs:** `1px solid #0a0a0c` outer frame (or `1px solid #e4e4e7` horizontal bar), sharp cells, active option inverted to solid `#0a0a0c` with white text (or underlined `2px solid #4338ca` for horizontal navigation tabs).
- **Specimens & interactive stages:** `1px solid #0a0a0c` outer border, split between white `#ffffff` and warm ledger `#f5f5f3` panes with a `1px solid #0a0a0c` divider. Code blocks stay light (`#ffffff` or `#f5f5f3` with `IBM Plex Mono` and cobalt highlights).
- **Tables:** `1px solid #0a0a0c` top and bottom rules, warm ledger `thead` (`#f5f5f3`), `1px solid #e4e4e7` row dividers, sentence-case headings, `IBM Plex Mono` tabular numeric cells, and crisp rectangular progress bars (`#4338ca` cobalt for Zils / top rank, `#a1a1aa` for baselines on `#e4e4e7` track).
- **Badges:** sharp rectangular tags. Zils / positive: `#eef2ff` background, `#4338ca` text, `1px solid rgba(67, 56, 202, 0.25)`. Neutral / deferred: `#f5f5f3` background, `#52525b` text, `1px solid #e4e4e7`. Audit flag / warning: `#ffedd5` background, `#9a3412` text.
- **Footer:** `2px solid #0a0a0c` top border on warm `#f5f5f3` ledger background, `64px` cobalt wordmark and one-line summary left, four navigation columns right, and a `1px solid #e4e4e7` bottom legal/tagline bar.

## Motion

- Keep motion minimal and strictly responsive to user interaction: `140ms`–`220ms` color, border, width, or chevron transitions.
- No scroll-triggered fade-ins, parallax, or ambient looping animations.
- Under `prefers-reduced-motion: reduce`, disable transitions cleanly.

# How to describe graphics

## 1. What this category decides, and its border

`cdsg` describes how **exact graphics** look: charts, diagrams, icons, infographics, cards, callout overlays, and picture markups.

What lives next door:
- Base colour roles, typefaces, elevation, and spacing live in `cdsl` (`look`); marks and core brand hues in `cdsb`.
- Pictures and diegetic lettering (`text-in-image`) live in `cdsi`; motion and camera paths in `cdsm`; wording and `heading-case` in `cdst`.
- Decks (`cdsd`), pages (`cdsp`), UI (`cdsu`), physical parts (`cdsc`), and generated media (generators).

## 2. Starting with `essence` and `construction`

Fill `essence` (`character`, `signature`, `never`) first—it alone makes a usable entry—then `construction`:

1. `look` — shared `cdsl` base for ground, ink, accent, palette, type, elevation, and spacing.
2. `geometry` — `geometric`, `pixel-grid`, `crisp-edges`, or `sketch` (add `projection` for 3D/isometric depth).
3. `paint` — `outline`, `solid`, `outlined-fill`, `gradient`, or `patterned`.
4. `stroke-width` — stroke thickness in `px` at `canvas-width` (or 96 dpi CSS `px`; `0` for no stroke).
5. `radius` — corner rounding in `px` at `canvas-width` (or 96 dpi CSS `px`; `0` for sharp).

Add `colour`, `typography`, `charts`, `diagrams`, `linework`, or `layout` only for decisions the entry needs.

## 3. Craft rules, breaking them, and typical mistakes

- **Optical mass & overshoot**: Solid fills outweigh monoline strokes; blur icons mentally and tune `element-gap` or `padding` rather than trusting bounding boxes. To stop curves looking smaller than flat edges, overshoot round tips slightly (`wegoplace` added `~1%` of capital height on round letters) and keep corners continuous (`slava`).
- **Single-path borders & cutouts**: Draw irregular or notched outlines as one solid pre-mixed path so overlapping semi-transparent strokes never darken at corners; cut a notch only when it means one consistent thing (`lexicommons` idea). *Break it*: use `fill-opacity` on overlapping data regions.
- **Icon restraint & vector tokens**: Keep small icons single-colour (`currentColor`) with negative space; save two-tone split fills for larger tiles so light halves stay visible on light grounds (`lexicommons` idea). Bind paints to `look` tokens (`fleet`) and keep decorative fills off reserved status hues (`lexicommons` idea).
- **Colour-vision safety**: ~`1 in 12` viewers confuse red–green (`one-shot`). Pair hue with lightness, pattern, or fixed glyphs (such as check, triangle, cross, dot in `fleet`), and check greyscale plus colour-vision simulation so opposite and adjacent states stay distinct (`one-shot`, `lexicommons` idea). *Break it*: `canvas-ground = "transparent"` markups over varied photos/video use bright colour-safe swatches plus white and near-black (`wip`).
- **Compositing headroom**: Leave margin above `4.5:1` for text labels on tinted fills so blending does not drop below minimum contrast (`fleet` raised muted ink to `4.6:1` on selected rows; `wegoplace` raised light semantic accents to `4.8–5.0:1` on warm washes).
- **Non-data ink & label separation**: Direct labels (`direct` or `callout`) beat distant legends (`urban`, `chartjunk`). Recolour quiet labels with muted ink tokens instead of `opacity < 1`, which shifts contrast over varying grounds (`wegoplace`). Over busy imagery use `label-backing` (`pill`, `box`, `scrim`, `halo`) and haloed leader stems with ringed anchor dots (`video-to-scene`). *Break it*: full `spines` and interior ticks fit technical plots.
- **Words on screen**: Separate flat overlays (`cdsg`) and scene-scale word art from diegetic scene text (`cdsi` `text-in-image`). Solid saturated type that appears in place beats glowing, translucent, or flying text (`one-shot`). Hold words at least for their spoken/sung duration, avoid blurred motion, show an active word once, and let `cdsm` cameras lead (`one-shot`). *Break it*: letter-by-letter reveals fit deliberate slowness (`one-shot`).
- **Vertical (`9:16`) safe area**: Keep overlay words in the centre column clear of player buttons (`one-shot` `type.md`; starting points: `~60%` middle band in `one-shot` `composition.md`, bottom `20%` and right `14%` chrome mask in `most-satisfying-animation`).
- **Scale floor, margins & markups**: Fine hatches or stripes can moiré or vanish (`most-satisfying-animation` kept `~3–4 px` minimum on moving scenes unless filtered). Keep marks clear of edges (`~5%` starting margin, `one-shot`) and avoid edges barely touching. Scale `px` fields via `canvas-width`; for picture markups `wip` starts at `canvas-width = 1000`, `stroke-width = 4` (`1–12`), `round` caps/joins.
- **Prompting & specimens**: Use **fields** for exact rules (no renderer names), **`words.md`** for optical notes, and `3–5` **`examples/`** for density. Lead with purpose, pair `never` vetoes with positive traits, and state in `note` what to follow and ignore.

**Typical mistakes and how to spot them**:
- *Wrong viewing size*: thumbnails hide bad joins and mushy type — inspect icons at real size and zoomed onto joins (`lexicommons` idea), and test one-glance clarity at `360–480 px` (`one-shot`, `most-satisfying-animation`).
- *Template thinking & rule capture*: reusable kits or rigid label rules make items identical or bend motion (`one-shot`) — compare specimens side by side; if swapping two loses nothing, rethink.
- *Fake polish*: glow, bloom, or translucent type hides weak contrast (`one-shot`) — strip effects and check in greyscale.
- *Symbols & hue-only states*: empty boxes (`one-shot`), meaningless notches (`lexicommons` idea), or unlabelled red/green marks — check whether shapes read without text.

## 4. Sublevels and shared entries

- **Sublevels** (`entries/<name>/<kind>/entry.toml`) record only changes—e.g. `/icons` (`canvas-width = 24`, `aspect = "1:1"`, `paint = "outline"`, `padding = 1`, `stroke-width = 2`, `radius = 2`, `element-gap = 2`). When changing `canvas-width`, re-set or `clear` all `px` fields.
- **Shared entries** (`shared/<name>/`) hold `+` modifiers—e.g. `dark`, `print` (`paint = "patterned"`, `mark-contrast-min = 4.5`), `sketch`, `picture-markup` (`canvas-width = 1000`, `canvas-ground = "transparent"`, `stroke-width = 4`, `round` caps/joins, `label-backing = "pill"`), `vertical-safe` (`aspect = "9:16"`).

## 5. Mixing

Mixing blends entries into a trial (`from = [...]`) or shifts one ("Ada, but warmer"):
- **In between**: normalise `px` fields to the chosen `canvas-width` first, plus `fill-opacity`, `mark-contrast-min`, frame density (`spines`, `gridlines`, `ticks`, `point-markers`), and `two-tone` / `mixed`.
- **Whole from one parent**: `look`, `polarity`, `canvas-ground`, `geometry`, `projection`, `paint`, `line-cap` + `line-join`, `dash-style`, `title-align`, `label-backing`, `legend-position`, `number-format`, `source-line`, `zero-baseline`, `curve-interpolation`, `flow-direction`, `connector-routing` + `arrowhead` + `node-shape` + `container-style`, `canvas-width`, `aspect`.
- **Pitfalls**: *two bosses on one page* (mixing header rules with heavy box frames); *weight clash* (`1px` strokes beside solid fills without tuning `element-gap`); *overloaded encoding* (`multi-series` + `patterned` + `point-markers = "all"`).
- **Identity & shifts**: write a fresh `character` and `signature`; keep `never` vetoes. For *"warmer"*: warmer `look`, higher `radius`, `round` caps/joins, `outlined-fill`, `monotone` curves, fewer `spines` (`["bottom"]`, `ticks = "none"`).

## 6. Together with others

| Neighbour | Must agree | May contrast on purpose |
|---|---|---|
| `cdsl` | `look` ground, polarity, typefaces, elevation, palette | `polarity = "dark"` + `look-surface`; tighter `radius` |
| `cdsb` | Core colours, mark clear-space, `never` vetoes | Muted context + `accent-highlight` beside vivid mark |
| `cdst` | `heading-case`, language variant, editorial register | Terser chart labels than running prose |
| `cdsd` / `cdsp` | Polarity, proportions, `mark-contrast-min`; omit redundant titles | Denser `spines`/`ticks` in print vs sparse slides |
| `cdsu` | `stroke-width`, `radius`, `line-cap`/`line-join` on system icons | Expressive charts or sketches inside neutral UI |
| `cdsm` | Crisp `pixel-grid`, steady `stroke-width`, camera leads words | Progressive reveal or animated `dash-style` flows |
| `cdsi` | `look` polarity and palette; `cdsi` owns `text-in-image`, `cdsg` overlays | Crisp vector callouts/markups over soft scenes |
| `cdsc` | Stroke weights survive `marking-method` and `wall-thickness` | Crisp engraved legends over rough `as-printed` surfaces |
| `cdsk` | Stage-legible `polarity`, `mark-contrast-min`, direct callouts | Sparse stage diagram beside dense technical handout |

## 7. Sample entry (invented)

> **Invented sample (`sample`)** — for illustration only. Never create files under `entries/` or `shared/`; names belong to the owner.

`entries/sample/entry.toml`:

```toml
contract = 1
about = "Invented sample: clean editorial chart and diagram style on a light base."
state = "draft"

[fields]
character = ["editorial", "austere", "direct"]
signature = "Left-aligned headline, direct end-of-line labels, and muted bars with one accent hue."
never = ["Never draw top or right spines; keep only the bottom baseline", "Never use 3D extrusions or drop shadows; keep flat 2D solid fills"]
look = "default"
geometry = "geometric"
paint = "solid"
stroke-width = 2
radius = 2
colour-strategy = "accent-highlight"
label-placement = "direct"
label-backing = "none"
title-align = "left"
source-line = "footer-split"
spines = ["bottom"]
gridlines = "value-axis"
ticks = "none"
zero-baseline = "always-for-length"
canvas-width = 760
aspect = "16:9"
padding = 24
```

`entries/sample/examples/multi-line/example.toml`:

```toml
contract = 1
shows = ["label-placement", "gridlines", "stroke-width"]
like = true
note = "Follow the direct end-of-line labels, muted horizontal gridlines, and 2px line weight; ignore the topic and numbers."
```

## 8. This form follows ...

- **Standards & schemes**: [W3C SVG 2](https://www.w3.org/TR/SVG2/painting.html), [DTCG 2025.10](https://www.designtokens.org/tr/2025.10/format/), [WCAG 2.2 1.4.11](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html), [3D projection](https://en.wikipedia.org/wiki/3D_projection), [Vega-Lite](https://vega.github.io/vega-lite/docs/config.html), [Matplotlib](https://matplotlib.org/stable/users/explain/customizing.html), [D2](https://d2lang.com/tour/style/), [Mermaid](https://mermaid.js.org/syntax/flowchart.html), [Graphviz](https://graphviz.org/docs/attrs/splines/), [Lucide](https://lucide.dev/contribute/icons/design-principles), [Urban Institute](https://urbaninstitute.github.io/graphics-styleguide/), [IBM Carbon](https://www.carbondesignsystem.com/building-blocks/data-visualization/chart-anatomy).
- **Perception & prompting**: [Axis Maps](https://www.axismaps.com/guide/visual-variables), [Chartjunk](https://en.wikipedia.org/wiki/Chartjunk), [Slava Shestopalov](https://slavashestopalov.com/optical-effects-user-interfaces/), [Gemini](https://aistudio.google.com/docs/image-generation), [OpenAI](https://developers.openai.com/api/docs/guides/image-prompting), [FLUX.2](https://docs.bfl.ai/guides/prompting_guide_flux2), [Claude](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), Recraft ([Logos](https://www.recraft.ai/docs/prompt-engineering-guide/visual-formats/logos-and-icons.md), [V4.1](https://www.recraft.ai/docs/api-reference/models/recraft-v4-1.md)).
- **Overlays, contrast & checks**: `one-shot`, `wip`, `fleet`, `video-to-scene`, `de-kat-windmill` (Imaginative Prompting, MIT); `wegoplace` (NeedWright LLC, MIT); `most-satisfying-animation` (Imaginative Prompting, CC BY 4.0 / MIT); and ideas in our own words from `lexicommons` (single-path solid borders, meaning-tied cutouts, icon tiers, and colour-vision pair separation).

**Where it departs and why**: omits renderer names; uses plain-English names (`dash-style`, `connector-routing`, `spines`, `radius`) with scheme synonyms in `about`; delegates base colours, type, and elevation to `cdsl` and casing to `cdst`; leaves chart kind to the order; and pairs `never` vetoes with positive replacements.

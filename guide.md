# How to describe graphics

## 1. What this category decides, and its border

`cdsg` describes how **exact graphics** look: charts, diagrams, icons, infographics, and data or social cards made from precise geometry and rules.

What lives next door and does not belong here:

- Base colours, accent, palette, typefaces, elevation, and spacing scale live in `cdsl` (looks), referenced here by `look`.
- Brand names, marks, and core brand colours live in `cdsb` (brand).
- Pictures, illustrations, and scenes made by an image model live in `cdsi` (images).
- Timing, easing, and movement over time live in `cdsm` (motion).
- Wording, label casing (`heading-case`), and editorial voice live in `cdst` (tone).
- Slide decks (`cdsd`), document pages (`cdsp`), interactive UI (`cdsu`), and physical parts (`cdsc`) live in their own categories; generated media belongs to generators.

## 2. Starting with `essence` and `construction`

Every entry begins with `essence` (`character`, `signature`, `never`), which alone makes a usable entry. Next, fill `construction`:

1. `look` — shared `cdsl` base for ground, ink, accent, palette, type, elevation, and spacing.
2. `geometry` — `geometric`, `pixel-grid`, `crisp-edges`, or `sketch` (and `projection` if 3D/isometric depth is used).
3. `paint` — `outline`, `solid`, `outlined-fill`, or `patterned`.
4. `stroke-width` — line thickness in `px` at `canvas-width` (or 96 dpi CSS `px` when unset; `0` for no stroke).
5. `radius` — corner rounding in `px` at `canvas-width` (or 96 dpi CSS `px` when unset; `0` for sharp).

Add `colour`, `typography`, `charts`, `diagrams`, `linework`, or `layout` only for decisions the entry needs.

## 3. What makes graphics recognisable, and how to describe one well

Two graphics can share stroke width, corner radius, and palette yet read as different styles. Perception research and graphic criticism point to four cues people spot at once:

- **Figure-ground mass & optical balance**: solid fills vs open-gap monoline strokes invert visual weight; blur icons in your mind—if dense blocks overpower sparse shapes, adjust `element-gap` and `padding` in `words.md` rather than trusting bounding boxes.
- **Selective visual variables**: hue and lightness pop pre-attentively (`colour-strategy = "accent-highlight"`), whereas shape and hatch patterns require scanning; name which variable carries the primary insight.
- **Non-data ink & frame austerity**: dropping outer `spines`, heavy gridlines, and separate legends (`label-placement = "direct"`) gives editorial clarity, while full frames and interior ticks signal technical plots.
- **Editorial framing**: left-aligned active headlines, top rules, and embedded `source-line` footers mark a style before a single number is read.

Use **fields** for exact rules (`stroke-width = 2`, `spines = ["bottom"]`; never name an engine or library), **`words.md`** for optical compensation (overshooting curved/pointed tips, squircle corner continuity), and **`examples/<name>/`** (`3–5` diverse specimens) for visual density and callout balance. Model makers agree on three prompting habits that also make entries clearer:

- **Say what to do, not only what to omit**: image and language models struggle with bare `"no ..."` lists; pair every prohibition in `never` with the positive surface or trait that replaces it (for example, pair *"never use shadows or gradients"* with `paint = "solid"` and flat matte fills).
- **Lead with deliverable and context**: name what the graphic is for before fine measurements.
- **Pick a non-trivial specimen**: in `example.toml`, state in `note` both **what to follow** and **what to ignore**.

## 4. Sublevels and shared entries

- **Sublevels** (`entries/<name>/<kind>/entry.toml`) record only what changes—for instance `/icons` (`canvas-width = 24`, `aspect = "1:1"`, `paint = "outline"`, `padding = 1`, `stroke-width = 2`, `radius = 2`, `element-gap = 2`), `/charts` (`spines`, `gridlines`, `zero-baseline`), or `/diagrams` (`connector-routing`, `arrowhead`, `node-shape`, `flow-direction`). Any sublevel that changes `canvas-width` must re-set or `clear` all inherited `px` fields (`stroke-width`, `radius`, `padding`, `element-gap`) so large chart margins do not crush a `24 px` icon. Use `clear = [...]` to drop an inherited field.
- **Shared entries** (`shared/<name>/`) hold modifiers combined with `+`—for instance `dark` (`polarity = "dark"`), `print` (`paint = "patterned"`, `mark-contrast-min = 4.5`), or `sketch` (`geometry = "sketch"`, `line-cap = "round"`, `line-join = "round"`).

## 5. Mixing

Mixing turns two or three graphic entries into a new entry (`from = [...]` in `entry.toml`), or shifts one by a modifier ("Ada, but warmer"):

- **Can lie in between**: choose `canvas-width` first and normalise each parent's `px` values (`stroke-width`, `radius`, `padding`, `element-gap`) to it before interpolating, along with `fill-opacity` and `mark-contrast-min`; frame and label density (`spines`, `gridlines`, `ticks`, `point-markers`) and balanced compromises on `colour-strategy` (`two-tone`) or `label-placement` (`mixed`).
- **Must be taken whole from one parent**: `look` (mix looks in `cdsl` first), `polarity`, `canvas-ground`, `geometry`, `projection`, `paint`, `line-cap` + `line-join`, `dash-style`, `title-align`, `legend-position`, `number-format`, `source-line`, `zero-baseline`, `curve-interpolation`, `flow-direction`, `connector-routing` + `arrowhead` + `node-shape` + `container-style`, `canvas-width`, and `aspect`. Half-sketch paths or mixed arrowheads break coherence at once.
- **What usually goes wrong**: (1) *two bosses on one page*—combining one parent's top rule and footer with another's heavy frame and legend creates chartjunk; (2) *optical weight clash*—mixing thin `1px` strokes with heavy solid blocks without rebalancing `element-gap`; (3) *overloaded encoding*—stacking `multi-series` colour, `patterned` hatches, and `point-markers = "all"`.
- **New `character` and `signature`**: combine surviving adjectives in `character`, keep non-negotiable vetoes in `never`, and write a **new `signature`** naming the fusion rather than copying both parents' signatures.
- **Single-adjective shift** (*"Ada, but warmer"*): point `look` to a warmer base (tinted off-white ground, warm charcoal ink); raise `radius`; set `line-cap` and `line-join` to `round`; soften `paint` from stark `outline` to `outlined-fill` with lower `fill-opacity`; switch `curve-interpolation` to `"monotone"` or `"cardinal"`; and relax box spines (`spines = ["bottom"]`, `ticks = "none"`).

## 6. Together with others

| Neighbour | Must agree | May contrast on purpose |
|---|---|---|
| `cdsl` (looks) | `look` reference: ground, ink polarity, typefaces, elevation, palette | `polarity = "dark"` with `canvas-ground = "look-surface"` on a card; tighter `radius` on icons/bars |
| `cdsb` (brand) | Core colours, mark clear-space, and `never` vetoes | Muted neutral chart context with one `accent-highlight` beside a vivid mark |
| `cdst` (tone) | `heading-case`, language variant, and editorial register | Terser labels in tight charts than fuller prose sentences |
| `cdsd` / `cdsp` | Ground polarity, proportions, `mark-contrast-min`; omit graphic title/source when slide or page supplies them | Denser `spines`, `ticks`, and `scientific` notation in print vs sparse slides |
| `cdsu` (ui) | `stroke-width`, `radius`, `line-cap`/`line-join` on system icons; `mark-contrast-min` | Expressive data charts or sketch diagrams inside a neutral UI shell |
| `cdsm` (motion) | `geometry` (`pixel-grid` stays crisp in motion) and consistent `stroke-width` | Progressive reveal or animated `dash-style` flows on static shapes |
| `cdsi` (images) | `look` polarity and colour discipline when sharing a canvas | Crisp `geometric` vector callouts (`cdsg`) over soft scenes (`cdsi`) |
| `cdsc` (cad) | Stroke weights and icon detail survive `marking-method` and `wall-thickness` | Crisp engraved/printed legends over rough `as-printed` surfaces |
| `cdsk` (keynotes) | Stage-legible `polarity`, `mark-contrast-min`, and direct callouts when graphics appear on slides or stage screens | Sparse slide/stage diagram beside a dense technical handout |

## 7. Sample entry (invented)

> **Invented sample (`sample`)** — for illustration only. Never create files under `entries/` or `shared/` without an approved review.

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

This form adopts terms and structures from opened standards, schemes, perception studies, and model prompting guides:

- **Vector, tokens & accessibility**: [W3C SVG 2 Painting](https://www.w3.org/TR/SVG2/painting.html) (`stroke-width`, `line-cap`, `line-join`, `dash-style`, `fill-opacity`, `crisp-edges`, `arrowhead`), [Design Tokens Format Module 2025.10](https://www.designtokens.org/tr/2025.10/format/) (`dimension`, `strokeStyle`, `look` token delegation), [WCAG 2.2 SC 1.4.11](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) (`mark-contrast-min`), and [3D projection](https://en.wikipedia.org/wiki/3D_projection) (`projection`, parallel field to `cdsi`).
- **Charts, diagrams & icons**: [Vega-Lite](https://vega.github.io/vega-lite/docs/config.html) (`padding`, `title-align`, `legend-position`, `number-format`, `zero-baseline`, `curve-interpolation`, `point-markers`), [Matplotlib rcParams](https://matplotlib.org/stable/users/explain/customizing.html) (`spines`, `gridlines`, `ticks`, `legend-position`), [D2](https://d2lang.com/tour/style/) & [Mermaid](https://mermaid.js.org/syntax/flowchart.html) (`flow-direction`, `node-shape`, `container-style`, `sketch`, `curve`), [Graphviz splines](https://graphviz.org/docs/attrs/splines/) (`connector-routing`), [Lucide Icon Design Principles](https://lucide.dev/contribute/icons/design-principles) (`pixel-grid`, `padding`, `element-gap`, `radius` as `corner-radius`), [Urban Institute](https://urbaninstitute.github.io/graphics-styleguide/), and [IBM Carbon](https://www.carbondesignsystem.com/building-blocks/data-visualization/chart-anatomy).
- **Perception & prompting guides**: [Axis Maps Visual Variables](https://www.axismaps.com/guide/visual-variables), [Chartjunk](https://en.wikipedia.org/wiki/Chartjunk), [Slava Shestopalov](https://slavashestopalov.com/optical-effects-user-interfaces/), [Google Gemini](https://aistudio.google.com/docs/image-generation), [OpenAI GPT-Image](https://developers.openai.com/api/docs/guides/image-prompting), [BFL FLUX.2](https://docs.bfl.ai/guides/prompting_guide_flux2), [Anthropic Claude](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), and Recraft ([Logos & Icons](https://www.recraft.ai/docs/prompt-engineering-guide/visual-formats/logos-and-icons.md), [V4.1 API](https://www.recraft.ai/docs/api-reference/models/recraft-v4-1.md)).

**Where it departs and why**: omits engine/library names and syntax so generators stay free to pick the renderer; uses plain-English compound names (`dash-style`, `connector-routing`, `spines`, and `radius` matching `cdsl`) with scheme synonyms noted in `about`; delegates base colours, typography, and elevation to `cdsl` (unlike all-in-one theme files such as `vega-themes` or `brand.yml`) and prose casing to `cdst`; leaves chart/diagram kind selection to the order (unlike `ChartMimic` or `FT Visual Vocabulary`); and expresses `never` as positive-paired constraints rather than tool-specific negative flags.

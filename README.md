# cdsg: design, graphics

**How exact graphics look.** Charts, diagrams, icons, infographics, cards, callout overlays, and picture markups made from precise geometry and rules.

| | |
|---|---|
| Family | `cds` (content design system): what is made to last and what generators draw from |
| Letter | `g`, graphics |
| Belongs here | exact graphic styles: charts, diagrams, icons, infographics, cards, callout overlays, picture markups |
| Serves | graphics generators (graphics) and other generators that draw exact graphics (see `cdsa/LOADING.md`) |
| Does not belong here | shared visual base (`cdsl`, looks); brand marks (`cdsb`, brand); pictures (`cdsi`, images); motion (`cdsm`); wording (`cdst`); decks (`cdsd`), pages (`cdsp`), UI (`cdsu`), CAD (`cdsc`); generated media (generators) |

## Layout

| Path | Holds |
|---|---|
| [form.toml](form.toml) | what can be decided |
| [guide.md](guide.md) | how to describe a graphic style well |
| [entries/](entries/README.md) | one folder per entry (`entry.toml`, `words.md`, `examples/`); sub-folders are sublevels |
| [shared/](shared/README.md) | descriptions combined with any entry (`a + b`) |

This repository follows the shared design layout (`cds/docs/LAYOUT.md`), concept (`cds/docs/CONCEPT.md`), and improvement loop (`cds/docs/LOOP.md`).

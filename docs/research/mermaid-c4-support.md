# Research: How well does Mermaid C4 support levels 1-3?

Issue: nakulbhuwalka/okf_knowledge#3. Researched 2026-12-02. Primary sources only; each claim cites its owner. Pages were read through a summarising fetch tool, so quotes marked "verbatim" come from that tool's extraction of the page, not from a manual read.

Sources:
- [M] Mermaid C4 docs: https://mermaid.js.org/syntax/c4.html
- [G] GitHub docs, creating diagrams: https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams
- [S] Structurizr DSL docs: https://docs.structurizr.com/dsl and https://docs.structurizr.com/export and https://docs.structurizr.com/dsl/example
- [P] C4-PlantUML repo README: https://github.com/plantuml-stdlib/C4-PlantUML
- [C] C4 model site: https://c4model.com/diagrams

## Answer in brief

Mermaid covers L1-L3 syntactically (`C4Context`, `C4Container`, `C4Component`), renders natively on GitHub, and is the lowest-friction option for diff-able docs. Its weak point is layout: there is no real auto-layout and no layout hints, so non-trivial diagrams need manual tuning. Tags/legend/sprites/links are unsupported. For anything beyond small diagrams, Structurizr DSL (single model, many views) is the better source of truth, with Mermaid as an export target.

## C4 levels (context)

[C] names four levels: system context (L1), containers (L2), components (L3), code (L4). It says "system context and container diagrams are sufficient for most software development teams" and lists supporting diagrams: system landscape, dynamic, deployment.

## Mermaid C4

Syntax and coverage [M]:
- Diagram types: `C4Context`, `C4Container`, `C4Component`, `C4Dynamic`, `C4Deployment`. L1-L3 are all ticked as supported. No system-landscape or code-level type was seen on the page.
- Elements: `Person`, `System`, `SystemDb`, `SystemQueue`, `Container*`, `Component*`, each with `_Ext` variants. Boundaries: `Boundary`, `Enterprise_Boundary`, `System_Boundary`, `Container_Boundary`.
- Relationships: `Rel`, `BiRel`, `Rel_U/D/L/R` (and long forms), `Rel_Back`, `RelIndex` (accepted for C4-PlantUML compatibility but the index is ignored; order of statements decides sequence).
- Styling that works: `UpdateElementStyle`, `UpdateRelStyle` (with `offsetX`/`offsetY` for label placement), `UpdateLayoutConfig($c4ShapeInRow, $c4BoundaryInRow)` (defaults 4 and 2).
- Stated as compatible with PlantUML: "Mermaid's C4 diagram syntax is compatible with plantUML."

Limitations stated by the docs [M]:
- Unchecked in the "unfinished features ... not supported in the short term" list: sprite, tags, link, Legend, `AddElementTag`, `AddRelTag`, shape/line-style helpers (`RoundedBoxShape`, `DashedLine`, ...). Signatures still show `$tags`/`$link` parameters, so they parse but should be treated as having no effect.
- Layout: "The layout does not use a fully automated layout algorithm." Position follows statement order; `Lay_U/D/L/R` are not planned. `Rel_*` direction macros exist but do not behave as in PlantUML layout control (per the page's summary; see uncertainties).

GitHub rendering [G]:
- GitHub renders Mermaid in fenced ```mermaid blocks in Markdown files, issues, PRs, discussions, wikis. The page does not list C4 specifically, and gives no Mermaid version number; it says to put `info` in a mermaid block to see the version in use. Whether every C4 macro works on GitHub's bundled version was not verified.
- PlantUML and Structurizr are not mentioned as natively rendered (so assume not).

Example (from [M], abbreviated):

```mermaid
C4Context
  Person(customer, "Banking Customer")
  System(bank, "Internet Banking System")
  Rel(customer, bank, "Uses")
  UpdateRelStyle(customer, bank, $offsetY="-40")
```

## Structurizr DSL

- Text DSL for defining a C4-based architecture model [S]. Cookbook covers system context, container, component, dynamic, deployment, custom/filtered/image views. Minimal example [S example]: `workspace { model { u = person "User"; ss = softwareSystem "Software System"; u -> ss "Uses" } views { systemContext ss { include * } } }`.
- Model/view separation: elements are defined once and views select from them (`include *`). The pages read did not explicitly state this as a design principle; it is inferred from the example and view docs, so treat as likely rather than quoted.
- Export [S export]: CLI `export -workspace ... -format <fmt>`; formats include `mermaid`, `plantuml`, `plantuml/structurizr`, `plantuml/c4plantuml`, `websequencediagrams` (dynamic only), `static`, `png`, `svg`, `json`. One file per view. The docs warn that export formats "do not support all shapes and features" of the native renderers.
- Trade-offs: needs the Structurizr tooling (CLI, local or server) and a render step; it is not rendered by GitHub. Benefit is consistency across L1-L3 views and ability to emit Mermaid or PlantUML for GitHub-visible output.

## C4-PlantUML

- MIT-licensed macro library [P]. Supports context/landscape, container, component, dynamic, deployment, and partial C4-styled sequence diagrams ("does not offer a full sequence diagram support").
- Layout control is richer than Mermaid: `Rel_U/D/L/R` force placement, `Lay_U/D/L/R` position unrelated elements, `LAYOUT_TOP_DOWN` / `LAYOUT_LEFT_RIGHT`, legends (`SHOW_LEGEND()`), tags (`AddElementTag`), sprites, `$link`.
- Include options: remote URL (needs network, always latest), local with `-DRELATIVE_INCLUDE`, or bundled stdlib `!include <C4/C4_Container>` (no network, last release) [P]. For agent/CI use the stdlib or local include is more reproducible.
- Caveats from [P]: `SHOW_LEGEND()` must be last; tag names cannot contain commas; PNG output drops links (use SVG); landscape layout changed in v2.12.0.
- Trade-offs: needs PlantUML (Java) and a render step; GitHub does not render it natively [G, by omission]. Output committed as SVG/PNG alongside source is a common workaround (not covered by the sources read).

## Comparison for agent-generated, diff-able docs

| Concern | Mermaid C4 | Structurizr DSL | C4-PlantUML |
|---|---|---|---|
| L1-L3 | Yes | Yes | Yes |
| Renders on GitHub natively | Yes (version caveat) | No | No |
| Layout control | Weak (statement order, shapes-per-row) | Tool-dependent (autoLayout in native renderer; not verified here) | Strong (Rel_*, Lay_*, layout flags) |
| Tags/legend/sprites/links | No | Supported natively (not verified in detail) | Yes |
| One model, many views | No (each diagram separate) | Yes (likely, see above) | No |
| Extra tooling | None | CLI/server | PlantUML + Java |
| Diff-ability | Good, line-per-element | Good | Good |

## Uncertainties

- Layout quality was assessed only from documentation statements; no diagrams were rendered, so "weak layout" is the docs' claim, not measured.
- The Mermaid page, as extracted, showed no "experimental" banner; older versions of the docs may have had one. Re-check the live page before relying on stability.
- GitHub's bundled Mermaid version is unknown; C4 support and bugs depend on it. Test with an `info` block.
- Structurizr `autoLayout`, styling and Mermaid export fidelity were not confirmed from the pages read (the DSL example page had only a system-context view).
- Fetch tool output is a model summary of each page; spot-check key quotes against the live pages.
- C4-PlantUML README's last ~21k characters were not read.

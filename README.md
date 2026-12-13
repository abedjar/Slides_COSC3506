# COSC 3506 · Software Engineering

A chapter-based Slidev course deck. Chapters 2 and 4 have compact and expanded study editions; future chapters can share the theme and Vue components while keeping their teaching narratives independent.

## Chapter versions

- `chapters/ch02/slides.md` is the original lecture-first version.
- `chapters/ch02v2/slides.md` is the expanded study edition, with more source detail, running examples, and a reusable `ProcessFigure` component.
- `chapters/ch04/slides.md` is the compact overview.
- `chapters/ch04v2/slides.md` is the complete study edition, retaining the source chapter sequence and coverage, with section dividers, recreated figures, applied examples, and presenter notes.

Start v2 with `npm run ch02v2`. Its `Example` blocks share one blue visual style so students can scan for worked applications. The figure component has variants for waterfall, incremental development, reuse, requirements, design, testing stages, the V-model, evolution, prototyping, incremental delivery, improvement, and maturity. Click each diagram step to display its explanation.

## Start a chapter

Run `npm run ch02`, `npm run ch02v2`, or `npm run ch04` to present a deck. `ch04` opens the complete 115-slide study edition; use `npm run ch04brief` for the compact overview. Build a web bundle with the matching `build:` script.

## Start Chapter 2

```sh
npm install
npm run ch02
```

Slidev opens the deck in the browser. Use the presenter view for speaker notes. Build an offline web bundle with `npm run build:ch02` or export a PDF with `npm run export:ch02`.

## Add another chapter

1. Create a folder such as `chapters/ch05/` and add `slides.md`.
2. Start with the same frontmatter as Chapter 2: `theme: ../../theme`, `layout: cover`, `title`, and `info`.
3. Add `ch05`, `build:ch05`, and `export:ch05` scripts to `package.json`.
4. Reuse shared components from `components/`; put chapter-specific Vue components beside that chapter if they should not be shared.
5. Link `chapters/ch05/components` to `../../components` so shared Vue figures are auto-imported, or import a chapter-specific component from that chapter folder. Give each slide a final HTML comment block with presenter notes.

Each chapter is run as its own deck, so later chapters can have distinct pacing and narratives without changing the shared visual system. The starter architecture is:

```text
chapters/
  ch02/slides.md
  ch02/components -> ../../components
  ch02v2/slides.md       # expanded study edition
  ch02v2/components -> ../../components
  ch04/slides.md       # compact requirements overview
  ch04/components -> ../../components
  ch04v2/slides.md    # full study edition
  ch04v2/components -> ../../components
  ch05/slides.md      # next chapter
components/            # shared interactive figures
  ProcessFigure.vue
  RequirementsFigure.vue
theme/
  package.json         # shared light theme defaults
  styles/index.css     # shared design tokens and layouts
```

## Design system

The theme uses a warm white canvas, near-black typography, restrained blue/coral/green accents, generous space, quiet dividers, and motion only where it clarifies a process. It is inspired by Apple’s light product pages without copying Apple marks or proprietary artwork. Keep titles short, build diagrams from editable HTML/SVG, and use one memorable scenario to connect abstract ideas.

## Chapter 4 · Requirements Engineering

Start the complete study edition with `npm run ch04`, build it with `npm run build:ch04`, or export it with `npm run export:ch04`. The compact overview remains available with `npm run ch04brief`. The study edition follows the source sequence, includes extra worked examples, recreates figures with the interactive `RequirementsFigure` component, and includes presenter notes.
# Slides_COSC3506

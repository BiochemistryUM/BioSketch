# Suite plan: splitting BioSketch into a set of tools

Status: agreed with the owner on 27 November 2026; this repository is restructured in place.
Done so far: step 1, the chemistry package (`packages/chem`, imported as `@biosketch/chem`). The app
itself still lives at the top of the repository (`src/`); it moves to `apps/sketch` when a second
app exists.
Paste this file as the first message of a new session, or keep it in `docs/` so every session reads it.

## Goal

BioSketch has grown beyond drawing. The data analysis, charts and chemistry are large enough to be
tools of their own. The suite is three tools, kept separate, that talk to each other to make
figures: drawing (Sketch), plots and their analyses (Analyze), and chemistry. They also link to
Claude.

The lab notebook is dropped (owner, 16 December 2026). A first version was built on the branch
`labbook/first-version` and is kept there, unmerged, should it ever be wanted again.

## Decision: one repository, several packages, several apps

Not three repositories. One person maintains this; separate repositories would mean separate
dependency trees, separate CI and version skew whenever shared code changes. One repository with
npm workspaces gives separate websites from shared code, and keeps the rule that one renderer
serves canvas and export.

```
packages/
  core/      types, doc model, richtext, palettes, geometry
  render/    the single SVG renderer (src/render/DocNodes.tsx)
  chem/      molecule.ts, sketch.ts, structure.ts, pubchem.ts, structures.ts (done; reaction.ts
             stays with the app until `core` exists, because it builds figure objects)
  charts/    chart.ts, chartCommands, chartParts, chartSamples, heatmap, venn
  analysis/  qpcr*, kinetics*, binding*, standardCurve/standard*, melt, plate*, survival, blot,
             chartTests, chartStats, distributions, nls, twoWay, statsReport, journalCheck
  io/        export, import, SVG/PNG/PDF
apps/
  sketch/    today's BioSketch (drawing, slides)
  analyze/   data analysis and plotting
```

The link between the tools is the document JSON (`src/model/types.ts`): a chart node made in
Analyze, or a molecule made with the chemistry, is placed in Sketch and drawn by the same renderer.

## Order of work

1. Extract `packages/chem` first. It is the smallest and cleanest piece: about 1,070 lines in
   `src/model`, importing only `types` and `nodes`, with its own tests and fixtures. It proves the
   workspace layout. BioSketch must keep working and all checks must pass.
2. Extract `packages/charts` and `packages/analysis` the same way (larger and more tangled;
   `chart.ts` alone is 3,273 lines).
3. Create `apps/analyze` on top of those packages.
4. No `apps/chem` yet: it becomes an app once there is enough to fill one.

## Chemistry: what to build later

- Embed, do not write: a structure editor (Ketcher), a 3D protein viewer (Mol*), cheminformatics
  (RDKit's JavaScript build). Licences and bundle sizes still need checking.
- Write ourselves: reaction schemes and mechanisms as editable SVG; molecules linked to their
  binding or kinetics data from `analysis`.

## Linking to Claude, in order of effort

1. Claude Code on the monorepo: a root `CLAUDE.md` plus one per package.
2. A way for Claude to hand a chart or a molecule to Sketch as document JSON, the same format
   the tools use between themselves.

## Open questions for the owner

- Name of the suite.
- Separate topic, undecided: tracking iPSC lines for the facility (Benchling paid plan with
  Registry and Inventory, or eLabFTW alongside free Benchling). A draft schema for an iPSC line
  record was offered and not yet written.

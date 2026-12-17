# Provenance embed (draft)

An interactive figure for one Dynamic PDB entry, part of the Prism project. The left pane shows the entry's provenance as a directed graph. The right pane shows details and API JSON for the node you click.

The figure argues that the database keeps provenance a conventional single-model archive record drops. A toggle greys the graph down to what that archive record would keep.

**Status:** draft with example data only. No real entry is loaded, and nothing here calls the Dynamic PDB API.

**Live page:** https://aburnim.github.io/dpdb-metadata-explorer/

## What it shows

- **Experiment picker:** X-ray + qFit, cryo-EM (EMPIAR L0), diffuse scattering (SBGrid L0), or all three linked by UniProt.
- **Layout:** fixed layered layout. Columns run L0 → L3, with runs between them. Rows are lanes:
  - an experimental data box that belongs to the entry
  - one model box per model; everything inside belongs to that model
  - the molecule shows as a subtitle under the entry, not as its own node
- **Nodes:**
  - artifacts (files), colored by level, L0 to L3
  - runs (software executions)
  - entry and models; click for the record
  - related datasets and external identifiers (references, not stored)
- **Metrics:** badges on each model, since metrics live in `ModelRevision.attributes.metrics[]`. Hover for the software.
- **Edges:** solid arrows follow `RunArtifact.direction` (`input` / `output`). Dashed arrows are references.
- **Detail pane:** the clicked node's fields, plus a collapsible "API JSON" block in API field names.
- **Toggles:**
  - **Single-model archive view:** greys the graph down to what a conventional archive record keeps, and drops every relationship arrow.
  - **All schema fields:** shows null and absent fields too.
  - **Relax:** switches to a physics (d3-force) layout for exploring.

## How to use

- **Online:** open the live page above.
- **Locally:**

  ```zsh
  open index.html
  ```

- **Drag** nodes to move them. **Scroll** to zoom. **Drag the background** to pan.
- **Needs internet:** d3 v7.9.0 loads from cdnjs. There is no build step and nothing to install.
- **Hosting:** GitHub Pages serves `index.html` from the root of `main`. Every merge to `main` updates the live page.

## How it was developed

- **Date:** drafted on 2026-11-19 with Claude Code. Experiment picker added 2026-11-19, layered layout and metric badges 2026-11-20, GitHub Pages 2026-12-17.
- **Field names:** checked against `prism-science/dynamic-pdb` `origin/main` at commit `39f943f` (2026-11-10).
  - `docs/schema/dynamic-pdb-schema-v0.2.0.md`
  - `backend/api/openapi.yaml`: the `Artifact`, `Run`, `RunArtifact`, `Metric` and `ModelRevision` schemas
- **Differences from the original brief:**
  - The schema has no `input_to`, `output_of` or `metrics_for` edges.
  - Polymer entities belong to the entry revision, not the model.
  - Filename, size and checksum belong to artifacts. Software and version belong to runs.

## Next steps

- Load one real entry from `GET /v1/entries/{id}`, its models and artifacts, and the active model revisions.

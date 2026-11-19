# Provenance embed (draft)

An interactive figure for one Dynamic PDB entry, part of the Prism project. The left pane shows the entry's provenance as a directed graph. The right pane shows details and API JSON for the node you click.

The figure argues that the database keeps provenance a conventional single-model archive record drops. A toggle greys the graph down to what that archive record would keep.

**Status:** draft with example data only. No real entry is loaded, and nothing here calls the Dynamic PDB API.

## What it shows

- **Nodes:** entry, polymer entity, models, artifacts, runs and metrics.
  - Artifacts are colored by level, L0 to L3.
  - Metrics are colored L3, since the schema defines L3 as evaluations such as fit statistics.
  - Entry, entity, model and run nodes are grey.
- **Edges:** run inputs and outputs follow `RunArtifact.direction` (`input` / `output`). Other edges are entry → entity, entry → model, model → artifact and metrics → model.
- **Layout:** force-directed (d3-force). A soft pull sorts nodes into L0 → L3 columns. Entry, entity and models have no level, so they float freely.
- **Detail pane:**
  - artifacts: name, level, type, format, size, sha256
  - runs: software name, version, command
  - metrics: the full `Metric` shape
- **API JSON pane:** the selected node in API field names. Metrics appear as an excerpt of `ModelRevision.attributes.metrics[]`.
- **Archive toggle:** keeps the entry, the entity, the deposited model, its coordinates, the structure factors and that model's metrics. It greys out everything else.

## How to use

Open `index.html` in a browser:

```zsh
open index.html
```

- **Drag** nodes to move them. **Scroll** to zoom. **Drag the background** to pan.
- **Needs internet the first time:** d3 v7.9.0 loads from cdnjs. There is no build step and nothing to install.

## How it was developed

- **Date:** drafted on 2026-11-19 with Claude Code.
- **Field names:** checked against `prism-science/dynamic-pdb` `origin/main` at commit `39f943f` (2026-11-10).
  - `docs/schema/dynamic-pdb-schema-v0.2.0.md`
  - `backend/api/openapi.yaml`: the `Artifact`, `Run`, `RunArtifact`, `Metric` and `ModelRevision` schemas
- **Differences from the original brief:**
  - The schema has no `input_to`, `output_of` or `metrics_for` edges.
  - Polymer entities belong to the entry revision, not the model.
  - Filename, size and checksum belong to artifacts. Software and version belong to runs.

## Next steps

- Load one real entry from `GET /v1/entries/{id}`, its models and artifacts, and the active model revisions.

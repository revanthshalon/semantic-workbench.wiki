# Spec map

The modules of Release 1, their features, and the order they are built in. Each module groups rows of the product [capability map](capability-map) by their letter, so every spec traces back to capability ids.

The specs in this folder are the source of truth. Where a spec consolidates an older page in `docs/`, the spec wins where the two differ. Each module is a folder: `README.md` is its overview and lists its features, and each feature has its own file. Every spec is written from [TEMPLATE.md](Spec-TEMPLATE).

## Modules

| Module id | Responsibility | Capabilities | Depends on | Consolidates | Specs |
|---|---|---|---|---|---|
| `ground-rules` | Behaviour every command and every module shares | X1 to X8, X10 | none | capability map §X | [ground-rules/](Spec-ground-rules): 7 features |
| `graph-model` | Domain types, ids, Build and Graph rules | G1 to G12 | `ground-rules` | [domain-model.md](domain-model), [graph-model.md](graph-model), ADRs 0002, 0012, 0016, 0017 | [graph-model/](Spec-graph-model): 19 features |
| `configuration` | Finding, reading and checking the configuration, and what `init` writes | C1 to C10, C14, C15 | `graph-model` | [configuration-guide.md](configuration-guide) | [configuration/](Spec-configuration): 14 features |
| `storage` | The store port, SQLite, `MemoryStore` | S1 to S3 | `graph-model` | [storage-model.md](storage-model), ADR 0006 | [storage/](Spec-storage): 17 features |
| `skills` | The shared skills and their links in the workspace root | K1 to K3 | `configuration` | [modes.md](modes), ADRs 0023, 0024 | [skills/](Spec-skills): 5 features |
| `workspace-indexing` | Projects, binaries, dependencies, compose, Dockerfiles, networks, links | W1 to W9, W13, W16, W15 (command words and scripts), C14, G10, I16 (the decision) | `configuration`, `storage` | [example-workspace.md](example-workspace) | [workspace-indexing/](Spec-workspace-indexing): 15 features |
| `code-indexing` | Python parsing, resolution, flow, FastAPI, pytest, reach | I1 to I6, I10, I14 to I23 (I16: the Python probe), W11, W14, W15 (matching), C15 (what it does) | `workspace-indexing` | [python-parsing.md](python-parsing) | [code-indexing/](Spec-code-indexing): 28 features |
| `queries` | The use cases behind `explore`, `node`, `query` (use case `search`), `callers`, `callees`, `impact`, `neighbors`, `files`, `deps`, `status` | Q1 to Q7, Q10 to Q14 | `storage`, `code-indexing` | [usage-guide.md](usage-guide) | [queries/](Spec-queries): 17 features |
| `command-line` | The `workbench` commands, the full `index` run, the `manual` command, and installation | U1 to U8, U11, M1 | `queries`, `configuration`, `skills`, `utcp-manual`, `workspace-indexing`, `code-indexing`, `storage` | [usage-guide.md](usage-guide) | [command-line/](Spec-command-line): 7 features |
| `utcp-manual` | The UTCP manual and its tool list, as a library (the `manual` command that prints it is in `command-line`, M1) | M2, M3, M5, M6, M8 | `graph-model` | [utcp-manual.md](utcp-manual) | [utcp-manual/](Spec-utcp-manual): 4 features |

Operational support (O, Release 3) gets its own module when Release 3 is specified.

## Build order

`ground-rules`, then `graph-model`, then `configuration` and `storage`, then `skills` and `workspace-indexing`, then `code-indexing`, then `queries`, then `utcp-manual`, then `command-line`.

This is the [roadmap](roadmap)'s order. `queries` reuses `code-indexing`'s file-change check for freshness, and its tests run on the indexed Acme Shop graph.

# Module: Storage: R1

Status: draft
Module id: `storage`
Capabilities: `S1` to `S3` (`S4` is deferred to Later)
Depends on: `graph-model`
Consolidates: [storage-model.md](storage-model), [capability map §S](capability-map#s-storage), the "Storing the model" section of [domain-model.md](domain-model#storing-the-model), [`examples/acme-shop/SCHEMA.md`](https://github.com/Revanthshalon/semantic-workbench/blob/develop/examples/acme-shop/SCHEMA.md) (storage names), ADRs [0006](ADR-0006-one-nodes-table-one-edges-table-typed-columns), [0007](ADR-0007-walks-run-above-the-store-port), [0008](ADR-0008-no-migrations-the-store-is-rebuilt), and the parts of [python-parsing.md](python-parsing) and ADR [0005](ADR-0005-source-is-read-from-files-not-stored) that say what is stored

## Objective

This module keeps the knowledge graph between commands. `workbench index` writes the graph into one SQLite file, and every query reads it back, so an AI tool's question is answered without parsing the workspace again. The rest of the program reaches the store only through one port, `GraphStore` with its `IndexWriter`, so a second store can be added later without touching the indexer or the queries, and walks are done above the port so that they behave the same on any store. The store is derived data: it records a format version, refuses a store of any other version, and is rebuilt by `workbench index --force` instead of migrated. `MemoryStore` implements the same port over a `Graph`, so the indexer and the queries are tested without SQLite, and one set of store tests proves that both stores behave alike.

When this module is done, the Acme Shop graph written through the port reads back equal on `MemoryStore` and on SQLite, every write of an index lands in one transaction, and every store test passes on both stores.

## Features

| Feature | Covers | Rules | Depends on |
|---|---|---|---|
| [store-port](Spec-storage-store-port) | `GraphStore`, `IndexWriter` (with `graph`), `Direction`, `NodeFilter`, `FileFilter`, `FileRef`, `ParsedFile`, `WorkspaceLayer`, `Analysis`, `Counts`, `StoreMeta`, `StoreError`; walks above the port | ST1, ST2, ST3 | none |
| [memory-store](Spec-storage-memory-store) | `MemoryStore`, the store tests and the `seed` helper they share | ST4 | store-port |
| [value-encoding](Spec-storage-value-encoding) | How each value is written into a column: ids, hashes, names, scope, origin, site, templates, shapes, arguments, flags, lists, times | ST5, ST6, ST7, ST8, ST9, ST10 | none |
| [sqlite-schema](Spec-storage-sqlite-schema) | The full SQL of format `2`: tables, checks, indexes, the edge `stage`, the full-text index and its triggers; what the schema enforces | ST11, ST12, ST13, ST14, ST15, ST49 | value-encoding |
| [opening-the-store](Spec-storage-opening-the-store) | `SqliteStore`, opening for reading or for writing, the connection settings, a missing file | ST16, ST17, ST18 | sqlite-schema, store-port |
| [format-version](Spec-storage-format-version) | `meta`, format version `2`, `WrongFormat`, no migrations | ST19, ST20, ST21 | opening-the-store |
| [row-mapping](Spec-storage-row-mapping) | Rows to domain values and back, for every table; the stage of an edge; the Acme Shop round trip | ST22, ST23, ST24, ST44, ST47 | value-encoding, sqlite-schema, store-port |
| [node-lookup](Spec-storage-node-lookup) | `node`, `nodes_named`, `nodes_of_file` | none | store-port, memory-store |
| [full-text-search](Spec-storage-full-text-search) | `search`: the full-text index, route full paths, filters and limit | ST25, ST50, ST51 | node-lookup |
| [reading-edges](Spec-storage-reading-edges) | `edges` out of, into, or both ways from a set of nodes, by kind | ST26 | store-port, memory-store |
| [reading-records](Spec-storage-reading-records) | `files`, `unreached_files`, `warnings`, `checkouts`, `counts`, `meta` | ST27 | store-port, memory-store |
| [reading-analysis](Spec-storage-reading-analysis) | `inferred_type`, `reached_by`, `reached_from`, `route_paths`, `route_paths_provided_by`, `unmatched_http_calls`, `unmatched_messages`, `payloads` | ST28 | store-port, memory-store |
| [index-transaction](Spec-storage-index-transaction) | `begin_index`, `commit`, the writer's view of its own writes, `--force`, the `meta` an index writes | ST29, ST30, ST31, ST32 | store-port, memory-store, opening-the-store, format-version |
| [replacing-a-file](Spec-storage-replacing-a-file) | `replace_file`, `remove_file`, the stage `1` edges into a deleted node | ST33, ST34, ST35 | index-transaction |
| [resolving-references](Spec-storage-resolving-references) | `clear_resolutions`, `unresolved`, `resolve`, `drop_reference`, `call_sites` | ST36, ST37, ST45, ST46 | index-transaction |
| [workspace-layer](Spec-storage-workspace-layer) | `rebuild_workspace_layer`: nodes updated in place, workspace edges, warnings, checkouts, entry file records | ST38, ST39, ST40, ST43, ST48 | index-transaction |
| [stage-two-results](Spec-storage-stage-two-results) | `replace_analysis`: delete the results of stage 2, then insert the new ones | ST41, ST42 | index-transaction |

## Shared decisions

These hold for every feature of the module. A feature repeats none of them. The [ground rules](Spec-ground-rules) apply as well.

### Where the store is

One SQLite file, `.workbench/graph.db` unless `storage.path` says otherwise. The [configuration](Spec-configuration-storage-and-analysis) resolves the path and hands it to the store; this module never reads the configuration. The file is derived data: deleting it loses nothing, and `workbench index --force` rebuilds it.

### The port is the only way in

The indexer and the queries use `GraphStore` and `IndexWriter` ([store-port](Spec-storage-store-port)) and nothing else. `src/use_cases` never names `SqliteStore` or `rusqlite`. Only `src/main.rs` builds a `SqliteStore` and hands it over.

### Which rules this module enforces, and how

The domain types are the first guard. The schema is the second, for the rules that are cheap to state in SQL. The schema enforces many rules owned by [graph-model](Spec-graph-model); [sqlite-schema](Spec-storage-sqlite-schema) lists them by id and owns none of them. Every rule the schema cannot state needs more than one row to decide, and `Graph::validate` checks it before anything is written.

Every read returns a set and promises no order. The `queries` module sorts what it shows, and applies every limit after sorting. The `ST` rules are this module's own. Their Enforced values mean:

- **Type**: the port's signatures cannot express a break.
- **Indexer**: kept by how the store writes during an index or answers a read, and proven by a store test or a unit test named in the feature.
- **CI**: a CI job fails when the rule breaks. Here that is `rust-test`, which runs every store test on both stores.
- **Review**: only a reviewer can catch a break.

### What "workspace node" and "stage 2 edge" mean here

- A **workspace node** is a node whose `kind_name().is_workspace()` is true ([node-kinds](Spec-graph-model-node-kinds)).
- A **workspace edge** is an edge whose `stage` is `workspace`: one written by `rebuild_workspace_layer`. Its provenance does not decide it: the layer's `Contains` edges from a project to its entry file have provenance `TreeSitter`.
- A **stage 2 edge** is an edge whose `resolved_by` is `Flow`, `RouteMatch`, `MessageMatch` or `CommandMatch`. That is every `Flow` edge, and every `Requests`, `Sends`, `Receives` and `Invokes` edge.
- The **stage 2 records** are the rows of `inferred_types`, `reach`, `route_paths` with `route_path_providers`, `unmatched_http_calls`, `unmatched_messages` and `message_payloads`.

### Store tests

A store test is a plain function generic over `S: GraphStore`, in `src/ports/outbound/store_tests.rs`. It is given a new, empty store, and is run twice: on `MemoryStore` in `memory_store.rs`, and on `SqliteStore` over a file in a `tempfile` folder in the SQLite adapter's tests. A test of Level **Store** is such a function. A test of Level **Unit** runs on one store only: SQLite for the schema and the encoding, `MemoryStore` for its own behaviour. No test here is of Level Binary, except those [one-index-at-a-time](Spec-ground-rules-one-index-at-a-time) owns.

The Acme Shop fixtures come from [graph-validation](Spec-graph-model-graph-validation): `fixtures::acme_workspace_layer()` (27 nodes, 54 edges) and `fixtures::acme()`. A store test seeds a store with the `seed` helper of [memory-store](Spec-storage-memory-store), which writes a `Graph` through the port. No store test fills a table by hand.

### Tech stack

| Crate | Why |
|---|---|
| `rusqlite` 0.43 with the `bundled` feature | The SQLite store. `bundled` builds SQLite with FTS5 and the JSON functions. It is blocking, so the port and every use case are plain `fn`: a single-process CLI runs one transaction at a time, so a futures runtime would add a runtime and the `Send` problem for nothing, and a later Memgraph adapter can run its own runtime inside a synchronous method ([ground rules](Spec-ground-rules#tech-stack)) |
| `serde_json` | The JSON arrays of lists, call-site arguments, collection shapes and candidates |
| `thiserror` | `StoreError` |
| `tempfile`, as a dev-dependency | A fresh SQLite file for each store test |

Each is added when first needed ([GR20](Spec-ground-rules#working-rules-gr)). No other crate is used in this module.

The SQL is written as text and run with `rusqlite` at run time. The bundled SQLite provides FTS5 and the JSON functions (`json_array_length`); the schema uses both.

### Commands

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features --locked
cargo deny check                               # when Cargo.toml or Cargo.lock changes
```

```bash
cargo test --locked ports::outbound::         # the port, MemoryStore and the store tests on it
cargo test --locked adapters::driven::store:: # the SQLite store, and the store tests on it
```

### Project structure

| Path | Holds |
|---|---|
| `src/ports/outbound/store.rs` | `GraphStore`, `IndexWriter` and every type they use |
| `src/ports/outbound/memory_store.rs` | `MemoryStore` |
| `src/ports/outbound/store_tests.rs` | The store tests and `seed`, `#[cfg(test)]` only |
| `src/adapters/driven/store/sqlite/mod.rs` | `SqliteStore`, opening, the format check |
| `src/adapters/driven/store/sqlite/schema.sql` | The SQL of format `2`, exactly as in [sqlite-schema](Spec-storage-sqlite-schema) |
| `src/adapters/driven/store/sqlite/encode.rs` | The value encoding |
| `src/adapters/driven/store/sqlite/rows.rs` | Rows to domain values and back |
| `src/adapters/driven/store/sqlite/read.rs` | The read operations |
| `src/adapters/driven/store/sqlite/write.rs` | `SqliteWriter` and the write operations |

### Code style

Every read of a row builds its value through the domain's constructors and `restore` functions, and a row that does not build is an error, never skipped. From `rows.rs`:

```rust
/// Reads a `framework` column back into a `Framework`. `app` is read only into `Fastapi`.
fn framework(name: &str, app: Option<&str>) -> Result<Framework, StoreError> {
    match (name, app) {
        ("none", None) => Ok(Framework::NoFramework),
        ("fastapi", app) => Ok(Framework::Fastapi { app: app.map(QualifiedName::parse).transpose()? }),
        ("angular", None) => Ok(Framework::Angular),
        (other, _) => Err(StoreError::Row { table: "nodes", message: format!("framework {other}") }),
    }
}
```

### Boundaries

- **Always:** reach the store through the port. Write every value with the encoding of [value-encoding](Spec-storage-value-encoding). Build every value read back through its constructor or `restore`. Run every store test on both stores. Change `schema.sql` and [sqlite-schema](Spec-storage-sqlite-schema) in the same change.
- **Ask first:** any change to the schema, which raises the format version ([ST20](Spec-storage-format-version#rules)). A new operation on the port. A new crate. A new `StoreError` variant.
- **Never:** a walk inside the store: a recursive query, or an operation that follows more than one step of edges ([ST2](Spec-storage-store-port#rules)). A migration. A write from a store opened for reading. `INSERT OR REPLACE` on `nodes`, which would delete the edges that start at the node. `VACUUM` on the store: `nodes` has a text key, so its `rowid` is not stable across a `VACUUM`, and `nodes_fts` points at rows by `rowid` (`content_rowid = 'rowid'`). Keeping anything in the store that cannot be rebuilt from the workspace. `src/use_cases` naming `SqliteStore` or `rusqlite`.

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Memgraph as a second store (`S4`), and `storage.backend: memgraph` | Later | On the roadmap and not designed. `src/adapters/driven/store/memgraph` stays a stub behind the `memgraph` feature |
| Resolving `storage.path` and its default, and refusing the Memgraph fields | `configuration` ([storage-and-analysis](Spec-configuration-storage-and-analysis)) | The store is handed a path |
| "Has a file changed?" and the racy-file rule (`check_file`) | `code-indexing` ([incremental-indexing](Spec-code-indexing-incremental-indexing)); `queries` reuses it ([freshness](Spec-queries-freshness)) | They read files through the `Files` port. The store only keeps `size`, `mtime` and the record's own `indexed_at` for them |
| One index at a time, one write transaction, a failed index changes nothing (`X5`) | `ground-rules` ([one-index-at-a-time](Spec-ground-rules-one-index-at-a-time)) | Owned there. [index-transaction](Spec-storage-index-transaction) implements it |
| Queries never write, and open the store read-only (`X1`) | `ground-rules` ([read-only-queries](Spec-ground-rules-read-only-queries)) | Owned there. [opening-the-store](Spec-storage-opening-the-store) offers the read-only open |
| The order of writes in an index: the workspace layer, then the files, then the references, then stage 2; and `Graph::validate` before writing | `workspace-indexing` ([index-workspace-layer](Spec-workspace-indexing-index-workspace-layer)), `code-indexing` ([analysis-pipeline](Spec-code-indexing-analysis-pipeline)) | The store writes what it is given, in the order it is called |
| The `--force` flag, and the sentences printed for each `StoreError` | `command-line` ([command-tree](Spec-command-line-command-tree), [wiring](Spec-command-line-wiring)) | The store returns the error; the command line words it |
| What a query does with `NotIndexed`: every query but `status` fails, `status` reports "Not indexed yet" | `queries` ([status](Spec-queries-status)) | The store only returns the error |
| The `Files`, `Git` and framework-probe ports, and the query result types | `workspace-indexing`, `queries` | Not the store's |
| Running stage 2 only from the changed nodes outward | Later | Stage 2 is replaced in full at every index. A speed-up, not missing behaviour |
| Batch sizes: how many rows go into one statement | Implementation | No behaviour depends on it |

## Open questions

| Question | Blocks |
|---|---|
| The template's Enforced values have none for "kept by the store, proven by a store test". This module uses Indexer for it. Should a value such as `Store` be added to TEMPLATE.md? | Nothing: the Enforced column of every `ST` rule may change name |
| Is `MemoryStore` compiled only for tests (`#[cfg(test)]`), or always? Nothing outside tests uses it in Release 1 | [memory-store](Spec-storage-memory-store), `#![allow(dead_code)]` removal |

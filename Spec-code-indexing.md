# Module: Code indexing: R1

Status: draft
Module id: `code-indexing`
Capabilities: `I1` to `I6`, `I10`, `I14` to `I18`, `I20` to `I23`, the Python part of `I16`, what `C15` does, and the matching of `W11`, `W14`, `W15` and `W17`
Depends on: `ground-rules`, `graph-model`, `configuration`, `storage`, `workspace-indexing`
Consolidates: [python-parsing.md](python-parsing), [capability map §I](capability-map#i-code-indexing), the matching parts of `W11`, `W14` and `W15`, the stage 2 parts of [storage-model.md](storage-model) ("Has a file changed?", "Writing the results of stage 2"), [`examples/acme-shop/stage1.py`](https://github.com/Revanthshalon/semantic-workbench/blob/develop/examples/acme-shop/stage1.py), [`stage2.py`](https://github.com/Revanthshalon/semantic-workbench/blob/develop/examples/acme-shop/stage2.py) and [`site/graph.json`](https://github.com/Revanthshalon/semantic-workbench/blob/develop/examples/acme-shop/site/graph.json), ADRs [0013](ADR-0013-read-every-file-then-analyse-from-each-root), [0014](ADR-0014-types-are-carried-only-when-every-caller-agrees), [0016](ADR-0016-framework-relationships-are-edges-of-their-own), [0017](ADR-0017-every-resolved-edge-records-its-rule), [0018](ADR-0018-http-calls-are-matched-to-routes-links-stay-declared), [0019](ADR-0019-messages-are-matched-to-declared-topics), [0020](ADR-0020-commands-are-nodes-and-services-invoke-them), and the Python probe of ADR [0015](ADR-0015-a-binarys-framework-is-decided-before-parsing)

## Objective

This module reads the Python source of every project into the graph and then analyses the finished graph. It serves the AI tools and people who ask `callers`, `impact` or `node` about code that spans several repositories. Stage 1 reads every file alone, keyed by its content hash, into nodes, `Contains` edges, unresolved references, call sites, bindings, returns and a file record. Stage 2 never reads a file. It resolves references within and across projects (2a), carries types and text through calls (2b), computes route paths (2c), matches HTTP calls to routes (2d), records which roots may run each node (2e), and matches messages to declared topics and queues and compose commands to `Command` nodes (2f). A file that has not changed is not read again. When the module is done, indexing the Acme Shop workspace gives exactly the graph in `examples/acme-shop/site/graph.json`, and indexing it twice reads no file and changes nothing.

## Features

| Feature | Covers | Rules | Depends on |
|---|---|---|---|
| [python-parser](Spec-code-indexing-python-parser) | `PythonParser`, `module_path`, `ParsedSource`, `ParseError`, the `File` node, same output every run | PP1 to PP7 | none |
| [file-walk](Spec-code-indexing-file-walk) | The files of a project: sorted, relative, links not followed, which files a parser claims | PW1 to PW4 | none |
| [incremental-indexing](Spec-code-indexing-incremental-indexing) | `check_file` with the racy-file rule, which files are read, `--force`, `--project`, files that are gone | PI1 to PI10 | python-parser, file-walk |
| [python-definitions](Spec-code-indexing-python-definitions) | Every node kind a Python file gives, qualified names, ordinals, what is not a node | PD1 to PD17 | python-parser |
| [node-details](Spec-code-indexing-node-details) | `doc`, `signature`, flags, `visibility`, `decorators`, `type_parameters`, annotations, defaults | ND1 to ND12 | python-definitions |
| [python-references](Spec-code-indexing-python-references) | Every unresolved reference a Python file gives, `type_only` imports, callbacks, `__all__` | PR1 to PR14 | python-definitions |
| [flow-facts](Spec-code-indexing-flow-facts) | Call sites, bindings and returns, with the shape of each value | PF1 to PF10 | python-references |
| [stub-files](Spec-code-indexing-stub-files) | `.pyi` files: their nodes, which definition wins, annotations that fill gaps, no reach | PS1 to PS4 | receiver-resolution |
| [name-lookup](Spec-code-indexing-name-lookup) | The lookup order inside a project, locals, relative and star imports, last definition wins, `Instantiates` | RS1 to RS11 | python-references |
| [cross-project-imports](Spec-code-indexing-cross-project-imports) | `ImportNames`, resolving across projects, a module ends at its `File` | RS12 to RS15 | name-lookup |
| [re-exports](Spec-code-indexing-re-exports) | Following re-exports in `__init__.py`, 8 steps, cycles | RS16, RS17 | cross-project-imports |
| [receiver-resolution](Spec-code-indexing-receiver-resolution) | Annotated receivers, names bound once, `functools.partial`, inherited members, the order of 2a's passes | RS18 to RS24 | name-lookup |
| [class-hierarchy](Spec-code-indexing-class-hierarchy) | `Extends` or `Implements`, `Overrides`, a base bound to a variable | RS25 to RS27 | receiver-resolution |
| [flow-types](Spec-code-indexing-flow-types) | 2b for classes: inferred types, element types, rounds, `analysis.flow_rounds`, `FlowRoundLimit` | FT1 to FT15 | flow-facts, receiver-resolution |
| [flow-text](Spec-code-indexing-flow-text) | 2b for text: the text of values, settings defaults, copies carried to callers and into client classes | FX1 to FX6 | flow-types |
| [framework-probe](Spec-code-indexing-framework-probe) | The Python framework probe of an entry file, and `FrameworkAppNotFound` | FW1 to FW4 | python-parser |
| [fastapi-routes](Spec-code-indexing-fastapi-routes) | When the profile runs, apps, routers, routes, `Mounts`, `Handles`, response models | FA1 to FA9 | python-references |
| [fastapi-providers](Spec-code-indexing-fastapi-providers) | `Injects` from `Depends`, `Security` and `dependencies=`, parameter sources, roles | FA10 to FA18 | fastapi-routes |
| [route-paths](Spec-code-indexing-route-paths) | 2c: full paths, the binaries that serve them, providers, tags, `uses_defaults` | RP1 to RP9 | fastapi-providers, flow-text, framework-probe |
| [http-call-matching](Spec-code-indexing-http-call-matching) | 2d: client calls, their method and path, matching, narrowing, `Requests`, unmatched calls, `HttpCallWithoutLink` | HT1 to HT16 | route-paths |
| [reach](Spec-code-indexing-reach) | 2e: roots, the edges followed, reach records, unreached files | RC1 to RC9 | http-call-matching, stub-files |
| [plain-binaries](Spec-code-indexing-plain-binaries) | How a binary with no framework starts: module-level code, the main guard, `asyncio.run`, `-m`, callbacks | PB1 to PB4 | python-references, reach |
| [pytest-fixtures](Spec-code-indexing-pytest-fixtures) | Test files and functions, fixtures by name, `usefixtures`, `autouse` | PT1 to PT8 | name-lookup |
| [argparse-commands](Spec-code-indexing-argparse-commands) | `Command` nodes, their options and their `Handles` edges | AP1 to AP9 | python-definitions, flow-types |
| [message-matching](Spec-code-indexing-message-matching) | 2f: producers and consumers of six libraries, brokers, `Sends`, `Receives`, payloads, `MessageWithoutLink` | MS1 to MS11 | flow-text |
| [command-matching](Spec-code-indexing-command-matching) | 2f: a compose service linked to the command it runs, `Invokes`, `CommandNotFound` | CM1 to CM7 | argparse-commands |
| [analysis-pipeline](Spec-code-indexing-analysis-pipeline) | The order of the stages, what runs again at each index, the output of stage 2, the Indexer rules of graph-model | SP1 to SP7 | every feature above |
| [acme-reference-graph](Spec-code-indexing-acme-reference-graph) | Acme Shop indexed from files equals the reference graph | none | analysis-pipeline |

The rule ids have two-letter prefixes so that they never collide with the one-letter ids of [graph-model](Spec-graph-model) or the `X` and `GR` ids of [ground-rules](Spec-ground-rules). The resolution features share one sequence, `RS1` onwards, and the two FastAPI features share `FA`. Each id is owned by exactly one feature.

## Shared decisions

These hold for every feature of the module. A feature repeats none of them.

### Principles

| Point | Decision | Why |
|---|---|---|
| A node holds only what its own file says | Anything that needs another file is an edge made by resolution, or a record computed by stage 2 | A file that has not changed never needs to be read again because another file changed |
| Read every file, then analyse from each root | Stage 1 reads every file the walk returns, whether or not a binary reaches it. Stage 2 runs over the finished graph | Code loaded by a string, libraries with no binary, and tests would otherwise vanish, and one changed file would no longer cost one read (ADR 0013) |
| Nothing is guessed | A reference that no rule resolves stays unresolved. A call with several candidates is stored as unmatched | A wrong edge costs more than a missing one |
| Provenance stays `TreeSitter` | Every edge stage 1 or 2a to 2f makes from code has the `TreeSitter` provenance. `Invokes` has the provenance of its command line. Every resolved edge records `resolved_by` | ADR 0017 |
| Deterministic | The same files give the same nodes, ids, edges and records, in every run and on every machine, whatever order files or nodes are visited in | The reference graph is compared byte for byte |
| A binary's framework is known before parsing | `workspace-indexing` decides it ([binary-frameworks](Spec-workspace-indexing-binary-frameworks)). This module gives that decision its Python probe and checks the app once the code is read | ADR 0015 |
| A profile's rules run on any file that imports the framework | The FastAPI rules read every file that imports `fastapi`, in any project. `argparse` rules read every file that imports `argparse` | A router module is never an entry, and may sit in a library with no binaries |
| Topics, queues and links are never created from code | Code is matched against what the configuration declares | ADRs 0004, 0018, 0019 |

### Tech stack

| Crate | Why |
|---|---|
| `tree-sitter` (`0.27`), `tree-sitter-python` (`=0.25.0`, exact) | Reads Python source into a syntax tree. The grammar is pinned exactly because node ids depend on spans; bumping it is Ask-first ([python-parser](Spec-code-indexing-python-parser)) |
| `ignore`, `globset` | The walk: `.gitignore` files and `exclude` patterns |
| `blake3` | Content hashes, through `ContentHash::of` ([content-hash](Spec-graph-model-content-hash)) |

Crates are added to `Cargo.toml` when first needed, with `cargo deny check` passing ([GR20](Spec-ground-rules#shared-decisions)).

### Commands

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features --locked
cargo test --locked index::          # this module's use-case tests
cargo test --locked parse::python    # the Python reader's tests
cd examples/acme-shop && python3 -I workspace.py && python3 -I stage1.py && python3 -I stage2.py && python3 -I merge.py
```

### Project structure

| Path | Holds |
|---|---|
| `src/adapters/driven/fs/walk.rs` | The `walk` of the `Files` port for the disk |
| `src/ports/outbound/parse.rs` | `LanguageParser`, `ParsedSource`, `ParseError` |
| `src/adapters/driven/parse/languages/python/mod.rs` | `PythonParser`, `module_path` |
| `src/adapters/driven/parse/languages/python/definitions.rs` | Nodes, details and `Contains` edges |
| `src/adapters/driven/parse/languages/python/references.rs` | Unresolved references |
| `src/adapters/driven/parse/languages/python/flow.rs` | Call sites, bindings, returns and shapes |
| `src/adapters/driven/parse/languages/python/fastapi.rs` | The FastAPI profile |
| `src/adapters/driven/parse/languages/python/argparse.rs` | `Command` nodes |
| `src/adapters/driven/parse/languages/python/probe.rs` | The framework probe |
| `src/use_cases/file_change.rs` | `check_file`, shared with the freshness of every answer |
| `src/use_cases/index/code.rs` | Incremental reading of code |
| `src/use_cases/index/symbols.rs` | `SymbolTable` |
| `src/use_cases/index/resolve.rs`, `resolve_imports.rs` | 2a |
| `src/use_cases/index/flow.rs` | 2b |
| `src/use_cases/index/routes.rs` | 2c |
| `src/use_cases/index/http.rs` | 2d |
| `src/use_cases/index/reach.rs` | 2e |
| `src/use_cases/index/messages.rs`, `commands.rs` | 2f |
| `src/use_cases/index/analysis.rs` | The stage 2 pipeline and its output |
| `tests/fixtures/acme/` | The Acme Shop source, copied from `examples/acme-shop/src/` |

### Code style

A rule's test is named after its id. From `src/use_cases/index/flow.rs`:

```rust
#[test]
fn rule_ft4_mock_in_a_test_stops_the_type() {
    let graph = two_callers("InvoiceRepo()", "Mock()");
    let out = carry_types(&graph, FlowRounds::new(10));
    assert!(out.inferred_types.is_empty());
}
```

### Testing strategy

| Level | Where | Used for |
|---|---|---|
| Unit | `#[cfg(test)] mod tests` beside the code | The parser on strings of Python. The resolver and every stage 2 step on graphs built by hand through the constructors. Incremental reading on `MemoryStore` with a `Files` and a parser written in the test |
| Store | `#[cfg(test)]` tests that open a SQLite store in a temporary folder | The Acme Shop workspace indexed from `tests/fixtures/acme/`, end to end |
| Binary | `tests/` | `workbench index` run as a process, where an exit code or standard error is asserted |

The expected stage 1 output of every Acme Shop file is `examples/acme-shop/out/stage1.json`, and the expected stage 2 output is `out/stage2.json`. Both use tree-sitter's line and column convention: lines from 1, columns from 0. Where those files and this spec differ, this spec wins and the script is fixed.

### What this module produces

| Output | Type, from graph-model | Written by |
|---|---|---|
| Nodes, `Contains` edges, unresolved references, call sites, bindings, returns, file records | [building-nodes](Spec-graph-model-building-nodes), [building-edges](Spec-graph-model-building-edges), [unresolved-references](Spec-graph-model-unresolved-references), [flow-records](Spec-graph-model-flow-records), [file-records](Spec-graph-model-file-records) | [replacing-a-file](Spec-storage-replacing-a-file) |
| Resolved edges and the references they replace | [building-edges](Spec-graph-model-building-edges) | [resolving-references](Spec-storage-resolving-references) |
| Inferred types, reach, route paths, unmatched HTTP calls and messages, payloads, `flow`, `requests`, `sends`, `receives` and `invokes` edges | [analysis-records](Spec-graph-model-analysis-records) | [stage-two-results](Spec-storage-stage-two-results) |
| Warnings `FrameworkAppNotFound`, `FlowRoundLimit`, `HttpCallWithoutLink`, `MessageWithoutLink`, `CommandNotFound` | [warnings-and-checkouts](Spec-graph-model-warnings-and-checkouts) | [index-transaction](Spec-storage-index-transaction) |

### Boundaries

- **Always:** build every value through its graph-model constructor. Name a rule's test after its id. Keep stage 1 free of any lookup into another file. Keep stage 2 free of any file read. Compare the Acme Shop result with `examples/acme-shop/site/graph.json`. Change this spec in the same change as the code it describes.
- **Ask first:** a new version of `tree-sitter-python`, which must keep every Acme id. Adding a construct to a coverage table, a client library, a resolution rule or a `Resolution` value. Changing the default or the meaning of `analysis.flow_rounds`. Changing the reference graph.
- **Never:** create a `Topic`, `Queue` or `ConnectsTo` edge from code. Guess between candidates. Give an edge from code a provenance other than `TreeSitter`. Read a file in stage 2. Make one file's nodes depend on another file.

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| TypeScript (`I7`), Angular (`I8`), HTML, CSS and SCSS (`I9`), and HTTP callers in TypeScript | R2 | One language at a time, completely |
| A language server (`I11`), Go (`I12`), LLM summaries (`I13`) | Later | Not designed |
| Flask, Django, Celery, Click and Typer profiles (`I19`) | Later | Each is a profile of its own |
| gRPC and GraphQL calls | Later | They come with the frameworks that serve them |
| Running stage 2 only from the changed nodes outward | Later | Running it in full is simple and gives the same graph (ADR 0013) |
| Starlette route lists, `APIRoute` subclasses, class-based views, `StaticFiles`, the OpenAPI document, response classes, CORS, security schemes, pydantic `Field(...)` constraints and validators | Later | Other shapes, or configuration of the running app |
| `pytest.mark.parametrize`, fixtures from pytest plugins | Later | Not read |
| Notebooks, Cython, dynamic code (`getattr` with a computed name, `importlib`, monkey patching, metaclasses, `exec`) | Not planned | No static form |
| `impact --tests`, API contracts, event contracts (`Q12` to `Q14`), and what `node`, `search`, `callers` and `files --unreached` print | `queries` | This module stores the facts; queries present them |
| Reading Dockerfiles, a service's command line, its command words, manifest scripts, the framework decision order, `FrameworkMismatch`, `EntryCommandMismatch`, `DockerfileUnreadable` | `workspace-indexing` | Owner decisions 1 and 2, ADRs 0015 and 0021 |
| The `Files` port, `FilesError`, and the `ProbeFramework` port | `workspace-indexing` | Owner decision 3. This module implements `walk` for the disk and `ProbeFramework` for Python. `LanguageParser` is this module's own port |
| Reading `analysis.flow_rounds`: its range `0` to `100` and its default `10` | `configuration` ([storage-and-analysis](Spec-configuration-storage-and-analysis)) | What the value does is this module's ([flow-types](Spec-code-indexing-flow-types)) |
| What `index` skips (`X4`) and how a parse failure is recorded (`X10`) | `ground-rules` ([file-selection-and-failures](Spec-ground-rules-file-selection-and-failures)) | Ground rules every module keeps |
| The record types and their Graph and Indexer rules | `graph-model` | This module keeps the Indexer rules and tests them in [analysis-pipeline](Spec-code-indexing-analysis-pipeline) |
| How `index --force` drops and recreates the tables | `storage` ([format-version](Spec-storage-format-version)) | This module only reads every file again |

## Open questions

| Question | Blocks |
|---|---|
| Release 1 crate versions for `ignore` and `globset` are not given anywhere | Adding the crates |
| Each feature lists its own open questions; none of them blocks another module | See each feature |

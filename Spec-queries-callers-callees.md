# Feature: Callers and callees

Status: draft
Module: [`queries`](Spec-queries)
Capabilities: `Q10`
Depends on: [node-ref](Spec-queries-node-ref), [walk](Spec-queries-walk)

## Objective

`callers` lists the functions and methods that call a node, each with the file and line of the call. `callees` lists what a node calls. Both cross projects. On a class, creating an instance counts as a call. Each call says how it was resolved, through an import, an annotation, a re-export or carried from callers (`Flow`), so a reader can tell a call that rests on every caller passing the same class from one read directly from the source. When it is done, both return the calls within a depth and a limit, in order, with the site and `resolved_by` of each.

## Interface

```rust
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct CallList { pub calls: Vec<Call> }

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct Call { pub node: Location, pub site: Option<Site>, pub depth: u32, pub resolved_by: Option<Resolution> }

pub async fn callers<S: GraphStore, F: Files>(
    ctx: &QueryContext<S, F>, node: &NodeRef, depth: Option<u32>, limit: Option<u32>,
) -> Result<Answer<CallList>, QueryError>;

pub async fn callees<S: GraphStore, F: Files>(
    ctx: &QueryContext<S, F>, node: &NodeRef, depth: Option<u32>, limit: Option<u32>,
) -> Result<Answer<CallList>, QueryError>;
```

`depth` is 1 by default, 1 to 10; `limit` is 20 by default, 1 to 100 ([budgets](Spec-queries-budgets)). `Call::site` and `resolved_by` are those of the `Calls` or `Instantiates` edge that reached the node ([building-edges](Spec-graph-model-building-edges), [provenance-and-resolution](Spec-graph-model-provenance-and-resolution)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY27 | `callers` walks inwards and `callees` outwards, over `Calls` and `Instantiates` only, to `depth`. An `Instantiates` edge into a class counts as a call of the class | Command |
| QY28 | Each call holds the node reached as a `Location`, the site of the edge that reached it, its depth, and that edge's `resolved_by`. Over the limit, the first `limit` calls are returned in order and `truncated` is `more than <limit> callers` or `more than <limit> callees` ([QY2](Spec-queries-query-results#rules)) | Command |

## Behaviour

**Across projects.** `callers` of Class `Invoice` gives `send_invoice` of `billing-api`, with the site of the call (QY27, QY28).

**Callees.** `callees` of `send_invoice` gives `Invoice` (QY27).

**How a call was resolved.** The caller of `InvoiceRepo.save` is `process`, with `resolved_by: Some(Flow)` (QY28).

**Deeper.** With `depth = 2`, the callers of each caller are added at depth 2 ([walk](Spec-queries-walk)).

**Over the limit.** A node with more callers than `limit` returns the first `limit`, in order, with `truncated` saying `more than <limit> callers` ([QY2](Spec-queries-query-results#rules)).

**No callers.** A node nothing calls gives empty `calls` and no error ([QY4](Spec-queries-query-results#rules)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| The node is not found or is ambiguous | `QueryError::NotFound`, `QueryError::Ambiguous` ([QY9](Spec-queries-node-ref#rules)) | `n/a` |
| Never indexed | `QueryError::Store(StoreError::NotIndexed)` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `callers_of_invoice_cross_projects` | Unit | `send_invoice` of `billing-api`, with the site of the call (QY27, QY28) |
| `callees_of_send_invoice` | Unit | `Invoice` (QY27) |
| `callers_over_the_limit_are_truncated` | Unit | A node given 25 callers in the test's fixture, `limit = 20`: 20 calls in order, and `truncated == Some("more than 20 callers")` (QY28) |
| `callers_show_how_each_call_was_resolved` | Unit | The caller of `InvoiceRepo.save` is `process`, with `resolved_by: Flow` (QY28) |
| `callers_at_depth_two_include_callers_of_callers` | Unit | A caller of a caller is listed with `depth == 2` (QY27) |
| `node_without_callers_gives_an_empty_list` | Unit | Empty `calls`, no error (QY4) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| The order of `calls`: by depth, then by what (qualified name, project, path and line)? | QY28's "in order" and its test |
| Whether `site` can be absent on a `Calls` or `Instantiates` edge, so whether `Call::site` is `Option` | `Call`'s final type |

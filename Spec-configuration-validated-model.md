# Feature: Validated model

Status: draft
Module: [`configuration`](Spec-configuration)
Capabilities: `C2`, `C10`
Depends on: [config-errors](Spec-configuration-config-errors), [raw-configuration](Spec-configuration-raw-configuration), [project-list](Spec-configuration-project-list), [binaries-and-frameworks](Spec-configuration-binaries-and-frameworks), [local-dependencies](Spec-configuration-local-dependencies), [runtime-links](Spec-configuration-runtime-links), [stacks](Spec-configuration-stacks), [storage-and-analysis](Spec-configuration-storage-and-analysis), [reserved-sections](Spec-configuration-reserved-sections), [cross-references](Spec-configuration-cross-references)

## Objective

This feature turns a `RawConfig` into the `Config` the rest of the tool uses: it checks the version and every rule of the data features, builds each value through its domain type, and applies the defaults. It never stops at the first problem, so one run of `workbench check` lists everything to fix. When it is done, `validate` returns a `Config` for the Acme Shop configuration and for `templates/config.yml`, and for a broken file returns every problem, each naming its rule and its field.

## Interface

```rust
// model.rs
/// The validated configuration of a workspace.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Config {
    pub projects: Vec<Project>,          // in file order, at least one
    pub stacks: Vec<SharedStack>,        // the top-level `compose` list, in file order
    pub storage: Storage,
    pub analysis: Analysis,
    pub notices: Vec<String>,            // one per reserved section read and not used (CF22)
}

// validate.rs
pub fn validate(raw: RawConfig) -> Result<Config, Vec<ConfigProblem>>;
```

`Project` is from [project-list](Spec-configuration-project-list), `SharedStack` from [stacks](Spec-configuration-stacks), `Storage` and `Analysis` from [storage-and-analysis](Spec-configuration-storage-and-analysis), `ConfigProblem` from [config-errors](Spec-configuration-config-errors).

**Defaults applied by `validate`**, each owned by its feature:

| Field | Default | Owner |
|---|---|---|
| `projects[].dependencies.discover` | `true` | [local-dependencies](Spec-configuration-local-dependencies) |
| `projects[].dependencies.local[].scope` | `DependencyScope::Build` | [local-dependencies](Spec-configuration-local-dependencies) |
| `storage.backend` | `StorageBackend::Sqlite` | [storage-and-analysis](Spec-configuration-storage-and-analysis) |
| `storage.path` | `.workbench/graph.db` | [storage-and-analysis](Spec-configuration-storage-and-analysis) |
| `analysis.flow_rounds` | `10` | [storage-and-analysis](Spec-configuration-storage-and-analysis) |

A default that only the files can give stays `None` in `Config`: `import_names`, `framework`, a stack's `name`, a project stack's `files`.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| CF2 | `version` is `1` | Build |
| CF24 | `validate` checks every rule and returns every problem it finds, never only the first. Each problem names its rule and the field it is about | Build |
| CF25 | A value outside its list (`language`, `dependency_manager`, `framework`, `scope`, `via`, `role`, `provider`), and a malformed `RelPath` field (`./x`, `/abs`, `a/../b`, empty, and a leading `..` in a project stack's `files`), are read as text by `parse` and reported by `validate` as a `ConfigProblem` with `ConfigRule::Cf25` and the field path of the value, together with every other problem. Neither is a `SyntaxError` | Build |

The rules `validate` checks: CF2, CF24 and CF25 here; [CF3, CF4, CF20](Spec-configuration-project-list#rules); [CF5](Spec-configuration-binaries-and-frameworks#rules); [CF6, CF7, CF8](Spec-configuration-cross-references#rules); [CF9, CF10](Spec-configuration-runtime-links#rules); [CF11, CF12](Spec-configuration-stacks#rules); [CF13](Spec-configuration-storage-and-analysis#rules); [CF22](Spec-configuration-reserved-sections#rules).

## Behaviour

**Acme Shop.** No problem: four projects, five binaries, five links, one shared stack, default storage and analysis, no notices.

**The complete sample.** `templates/config.yml` gives no problem and three notices.

**The smallest configuration.** No problem: one project, `billing-api`, with no binaries, links or stacks.

**An unknown language.** `language: ruby` on the first project gives CF25 at `projects[0].language`, and any other problem in the file is listed with it (CF24, CF25).

**A malformed path.** `entry: ./src/main.py` gives CF25 at the field of that `entry`; so do `/abs`, `a/../b` and an empty `entry` (CF25).

**Another version.** `version: 2` gives CF2 at `version`.

**Every problem at once.** A file with a project id `Billing` (CF3), a link naming binary `relay` that does not exist (CF7), and two stacks listing the same compose file (CF11) gives three problems, one per rule (CF24).

## Errors

Every message is an exact template, and a problem prints as `<field>: <message> (<rule id>)` ([config-errors](Spec-configuration-config-errors#messages)). `<list>` is the allowed names, each in double quotes, joined by `, ` and ` or ` before the last.

| Condition | Error or code | Field and message | Exit code |
|---|---|---|---|
| `version` other than `1` | `ConfigProblem { rule: Cf2, .. }` | `version`: `must be 1, not <version>` | `1` |
| A value outside its list | `ConfigProblem { rule: Cf25, .. }` | The value's field: `"<value>" is not one of <list>`. The lists are `language`: `"python" or "typescript"`; `dependency_manager`: `"poetry", "uv", "npm", "pnpm", "yarn" or "bun"`; `framework`: `"fastapi", "angular" or "vanilla"`; `scope`: `"build" or "dev"`; `via`: `"http", "grpc", "topic", "queue" or "database"`; `role`: `"publish" or "subscribe"`; `provider`: `"copilot-cli", "ollama" or "claude"` | `1` |
| A malformed `RelPath` field | `ConfigProblem { rule: Cf25, .. }` | The path's field: `"<path>" is not a plain relative path: no leading "./" or "/", no "..", and not empty` | `1` |
| Any rule broken | `Err(Vec<ConfigProblem>)` with every problem; `load` wraps it in `ConfigError::Invalid` ([loading](Spec-configuration-loading)) | One line per problem | `1` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_cf2_version_must_be_1` | Unit | `version: 2` gives exactly one problem, `Cf2` at `version` |
| `acme_configuration_is_valid` | Unit | No problems, four projects, five binaries, five links |
| `complete_template_is_valid` | Unit | `templates/config.yml` gives no problems, and three notices |
| `smallest_configuration_is_valid` | Unit | The four-field example gives one project, `billing-api`, and no problems |
| `rule_cf25_unknown_language_is_a_problem` | Unit | `language: ruby` gives exactly one problem, `Cf25` at `projects[0].language`, not a `SyntaxError` |
| `rule_cf25_malformed_path_is_a_problem` | Unit | `entry` set to `./x`, `/abs`, `a/../b` and an empty string, each in turn, gives exactly one problem, `Cf25` at the `entry` field |
| `rule_cf25_stack_file_with_leading_dots_is_a_problem` | Unit | A project stack file `../docker-compose.yml` gives exactly one problem, `Cf25`, at `projects[0].compose.files[0]` |
| `rule_cf25_is_reported_with_other_problems` | Unit | A file with `language: ruby` and `version: 2` gives two problems, `Cf2` and `Cf25` (CF24) |
| `every_problem_is_reported` | Unit | A file breaking CF3, CF7 and CF11 gives three problems, with rules `Cf3`, `Cf7` and `Cf11` (CF24) |
| `validate_applies_the_defaults` | Unit | The Acme configuration gives `discover: true` on every project, backend `Sqlite`, path `.workbench/graph.db`, `flow_rounds` `10` |
| `rule_cf2_message_text` | Unit | `version: 2` prints `version: must be 1, not 2 (CF2)` |
| `rule_cf25_message_text` | Unit | `language: ruby` prints `projects[0].language: "ruby" is not one of "python" or "typescript" (CF25)`; `entry: ./x` prints `projects[0].binaries[0].entry: "./x" is not a plain relative path: no leading "./" or "/", no "..", and not empty (CF25)` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| `CF14` to `CF19` | `workspace-indexing` | They need the files on disk ([README](Spec-configuration#rule-ids)) |

## Open questions

| Question | Blocks |
|---|---|
| The order of the problems in the list: file order, or rule order? The sources do not say | validated-model, manage-output |
| When a project's `id` breaks CF3, which id do references to it match against: the raw text, or none? Matching the raw text would keep one mistake to one problem | validated-model |

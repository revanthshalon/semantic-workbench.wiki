[Home](Home)

**Design and reference**

- [Glossary](GLOSSARY)
- [Capability Map](capability-map)
- [Competitive Analysis](competitive-analysis)
- [Configuration Guide](configuration-guide)
- [Domain Model](domain-model)
- [Example Workspace: Acme Shop](example-workspace)
- [The Graph Model](graph-model)
- [Modes, Contexts and Skills](modes)
- [Product Vision](product-vision)
- [Python Parsing](python-parsing)
- [Roadmap](roadmap)
- [Storage Model](storage-model)
- [Usage Guide](usage-guide)
- [The UTCP Manual](utcp-manual)

**Module specs**

- [Spec: Graph model: R1](Spec-graph-model)
- [Spec: Ground rules: R1](Spec-ground-rules)
- [Spec template](Spec-TEMPLATE)
- [Spec map](Spec-capability-map)

**Decisions (ADRs)**

- [One graph for the whole workspace, rooted at one workspace node](ADR-0001-one-graph-rooted-at-the-workspace)
- [A node id is computed: BLAKE3, 64 bits, 16 hex characters](ADR-0002-node-ids-are-computed-with-blake3)
- [The graph changes only when `workbench index` is run](ADR-0003-the-graph-changes-only-on-index)
- [What the tool cannot read is declared by hand, not guessed](ADR-0004-runtime-links-are-declared-by-hand)
- [The graph stores where source code is, not the code](ADR-0005-source-is-read-from-files-not-stored)
- [SQLite holds one table of nodes and one of edges, with typed columns](ADR-0006-one-nodes-table-one-edges-table-typed-columns)
- [A walk is done in the core, never inside the store](ADR-0007-walks-run-above-the-store-port)
- [The store has no migrations; a new format means a rebuild](ADR-0008-no-migrations-the-store-is-rebuilt)
- [Flat query commands, one MCP tool for each, and `explore` first](ADR-0009-flat-commands-one-mcp-tool-each)
- [A warning is a structured record, not a line of text](ADR-0010-warnings-are-structured-records)
- [The MCP server has modes, and the operational mode reaches a deployment only through SSH, read-only](ADR-0011-mcp-modes-and-read-only-operations-over-ssh)
- [A node kind carries its own data, and code nodes hold no language](ADR-0012-node-kinds-carry-their-own-data)
- [An index reads every file, then analyses the graph from each root](ADR-0013-read-every-file-then-analyse-from-each-root)
- [Types are inferred only when all the evidence agrees; text is carried to each caller](ADR-0014-types-are-carried-only-when-every-caller-agrees)
- [A binary's framework is decided before parsing; a framework's rules read every file that imports it](ADR-0015-a-binarys-framework-is-decided-before-parsing)
- [What a web framework does with code is held by three edge kinds of their own, and a route's full path by a record of its own](ADR-0016-framework-relationships-are-edges-of-their-own)
- [Provenance stays coarse, and every resolved edge records the rule that resolved it](ADR-0017-every-resolved-edge-records-its-rule)
- [HTTP calls in code are matched to routes; runtime links stay declared](ADR-0018-http-calls-are-matched-to-routes-links-stay-declared)
- [Producers and consumers in code are matched to declared topics and queues](ADR-0019-messages-are-matched-to-declared-topics)
- [Command-line commands are nodes, and a service is linked to the command it runs](ADR-0020-commands-are-nodes-and-services-invoke-them)
- [Dockerfiles are read for the command line a service runs](ADR-0021-dockerfiles-are-read-for-the-command-a-service-runs)
- [AI tools reach the graph through UTCP, not an MCP server](ADR-0022-ai-tools-reach-the-graph-through-utcp)
- [Skills reach AI tools through links in the workspace root](ADR-0023-skills-reach-ai-tools-through-links-in-the-workspace-root)
- [Claude Code and GitHub Copilot reach the graph through the command line, guided by the `workbench` skill](ADR-0024-claude-code-and-copilot-use-the-command-line-guided-by-a-skill)

**Implementation plan**

- [Implementation Plan: Overview](Plan-00-overview)
- [Step 1: Domain Types Implementation Plan](Plan-step-1-domain-types)
- [Step 2: Configuration Implementation Plan](Plan-step-2-configuration)
- [Step 4: Workspace Indexing Implementation Plan](Plan-step-4-workspace-indexing)
- [Step 5: Python Parsing Implementation Plan](Plan-step-5-python-parsing)
- [Step 6: Queries Implementation Plan](Plan-step-6-queries)
- [Step 7: Command Line Implementation Plan](Plan-step-7-command-line)
- [Step 8: UTCP Manual Implementation Plan](Plan-step-8-utcp-manual)


# Changelog

All notable changes to the Ontology Viewer extension are documented in this file.

[日本語](CHANGELOG.ja.md)

## [Unreleased]

## [0.5.2] — Deprecated: moved to Ontology-Driven Development

This extension is deprecated and has moved to [Ontology-Driven Development](https://marketplace.visualstudio.com/items?itemName=AkihiroYAGASAKI.ontology-driven-development) (`AkihiroYAGASAKI.ontology-driven-development`). Please install it and uninstall Ontology Viewer. This release only adds the deprecation notice to the README, the Marketplace page, the display name and the description; the extension's behavior is unchanged from 0.5.1.

## [0.5.1] — Hands-on tutorials with Claude Code

The extension itself is unchanged from 0.5.0; this release adds documentation and examples.

- **Hands-on tutorials with Claude Code** — [Tutorial 8](docs/en/tutorial-8-claude-code-object-ontology.md) runs tutorial 6's delivery scenario with Claude Code as the agent and a ready-made MCP server (`examples/claude-code/object-ontology-mcp`). The server serves the exported action tools, checks every precondition, and refuses an action whose check is not implemented yet. [Tutorial 9](docs/en/tutorial-9-claude-code-semantic-web.md) has Claude Code answer tutorial 7's questions by writing and running SPARQL with a local command (`examples/claude-code/semantic-web-sparql`) that uses the same engine as the SPARQL panel. Every transcript comes from a real run. The examples have their own tests and CI job, a root test keeps their copies of the samples and exports in sync, and they are not included in the published extension.
- **Illustrated primer for the hands-on tutorials** — `examples/claude-code/guide` explains the scenario, the problem and the steps of tutorials 8 and 9 with illustrations and diagrams, in English and Japanese, including an interactive view of the transitive-query trap and captioned videos of the tutorials' terminal parts with a guide to what to watch for. It is published on [GitHub Pages](https://yaggytter.github.io/vscode-ontology-viewer/), and tutorials 8 and 9 link to it.

## [0.5.0] — Object Ontology and AI-agent workflows

- **Object Ontology documents** (`*.oont.yaml`, `*.oont.yml`, `*.oont.json`) — a new, object-centric ontology format inspired by operational platforms such as Palantir Foundry: object types with typed properties and primary keys, link types with cardinality (optionally foreign-key backed), interfaces, **action types** (parameters, logic rules, validations, side effects), and optional example objects. The format is this extension's own; it is not Palantir's file format. Files keep their YAML/JSON language mode and are recognized by file name (or, for an untitled document, by an `objectOntology:` first key), so ordinary YAML and JSON files are never claimed.
- **Diagram support** — object types, interfaces (hexagons), link types with cardinality badges, and implements/extends edges in the Schema view; the RDF view shows the document's RDF projection. With **Compact** on, the projection's `oont:` bookkeeping values (`apiName`, `dataType`, `required`, ...) are folded into the nodes they describe, which halves the node count of the bundled samples; example-object values stay as nodes. A new **Actions** panel lists action types with their parameters, effects, preconditions and side effects, and outlines the object types each one touches.
- **Safe YAML editing from the diagram** — add object types, properties and link types, rename, describe, retype and delete. Every edit is a surgical text change (comments and layout are kept) that is re-parsed and verified before it is applied; primary keys, title properties and link types used by an action are protected. JSON files are view-only, with a one-click conversion to YAML.
- **Problems panel and outline** — YAML syntax errors, unknown fields, broken references and duplicate example keys are reported at their exact range. A bundled JSON Schema adds validation and completion for `*.oont.json` (and for `*.oont.yaml` with the Red Hat YAML extension).
- **SPARQL for Object Ontologies** — queries run over an RDF projection that uses OWL terms plus an `oont:` vocabulary for link types, actions, parameters and rules. Eight new example queries cover object types, links, "what can be done to each type", aggregation and searching around links between example objects.
- **AI-agent exports** — *Export Actions as AI Agent Tools* writes action types as tool definitions (name, description, JSON Schema input) in the shape used by MCP and function-calling APIs; *Export Ontology Summary for LLM Context* writes a compact Markdown description for system prompts; *Export Object Ontology as Turtle* bridges to Semantic Web tooling. Exports open as untitled documents; the extension makes no network calls and calls no LLM.
- **New samples** — `cafe-orders`, `delivery-ops`, `plant-maintenance` and `support-desk` Object Ontologies with built-in agent scenarios, and Semantic Web samples for GraphRAG (`product-compatibility`), a bilingual SKOS glossary (`glossary-skos`), DCAT/PROV provenance (`dataset-catalog`), schema.org entity linking (`research-kg`) and an OWL version of the delivery domain (`delivery-ops.ttl`) for side-by-side comparison.
- **New documentation** — tutorials for Object Ontologies, Object Ontologies with AI agents, and Semantic Web ontologies with LLMs, plus a use-case catalog and a guide to choosing between the two styles.
- **Labels follow the VS Code display language** — when a class or property has labels or comments in several languages (`rdfs:label "Component"@en, "部品"@ja`), the diagram, Inspector, outline and hover show the one matching the display language, then an untagged one, then English. Previously the last one in the file was shown whatever the language. Renaming or describing such a node from the diagram now rewrites the value that is shown and keeps its language tag; before, it rewrote the first value, which could be a different language from the one on screen. Documents without language tags render exactly as before.
- Every existing RDF sample's graph and schema model is now pinned by golden snapshot tests, so the new document kind cannot change how RDF files render.
- Updated development dependencies (Vitest 5, happy-dom 21.0.4, and patched transitive packages) to clear published advisories. All affected packages were development-only and absent from the packaged extension.

## [0.4.0] — Readable triples view

- **Compact triples view** (on by default) — the raw Triples view now folds standard-vocabulary sink nodes (`xsd:string`, `rdfs:Resource`, `rdf:nil`, ...) into the nodes that point at them, so a datatype property reads `createdAt / range: dateTime` instead of drawing an edge to a shared hub. Nothing is discarded: every folded statement appears on its subject, and a **Compact** checkbox in the toolbar shows them as nodes again. It is a checkbox rather than a pressed button because compaction is an independent on/off, unlike the mutually exclusive Schema/Triples selection, and because a checkbox states its value without depending on a fill colour. A node is folded only when its IRI is in a standard vocabulary *and* the document states nothing about it, so a term you have described keeps its node.
- **Schema view suggestion** — a document that draws more than 120 nodes as raw triples now offers a one-click switch to the Schema view, which presents the same ontology as classes and relations.
- Release validation now fails if an untracked file is sitting in `samples/`. `vsce package` bundles the working directory rather than the git index, so a scratch ontology left there would be published without appearing in any diff — which is exactly what this release was about to do.
- Updated two development dependencies to clear a high-severity `fast-uri` advisory and a moderate `qs` advisory. Both were development-only and absent from the packaged extension, so published builds were never affected.

## [0.3.0] — SPARQL Query

- **SPARQL query panel** — run SPARQL 1.1 queries (SELECT, ASK, CONSTRUCT/DESCRIBE) against the open ontology directly from the diagram. Open it with the **SPARQL** toolbar button, type a query, and press **Run** (or `Ctrl`/`Cmd`+`Enter`). Results appear as a text table (variable bindings, a boolean for ASK, or subject/predicate/object rows for CONSTRUCT). Queries run entirely in the extension host via [Comunica](https://comunica.dev/); nothing leaves your machine.
- **Graph-linked results** — matched entities are reflected on the diagram. Choose **Highlight** to accent the matching nodes and their connecting edges, **Filter** to dim everything that did not match (composable with the existing search and focus filters), or **No graph effect** for a text-only result.
- **Results are matched per view.** A query that returns only literals still highlights the resources it was about: returned literals are traced back to the resources carrying them, so you don't have to project a variable just to see it on the diagram. Instance-level matches light up their class in the class-centric **Schema** view, and the individuals themselves in the **Triples** view.
- **Nine built-in example queries**, offered from a picker in the panel, forming a beginner-first ladder from "show me anything" through OPTIONAL, FILTER, aggregation, ASK, and CONSTRUCT. Each is self-contained and runs against any ontology; selecting one explains what it demonstrates.
- New tutorial: [Ask Questions with SPARQL](docs/en/tutorial-4-sparql.md), plus SPARQL entries in [Troubleshooting](docs/en/troubleshooting.md) for the two results that most often look like bugs (a query that highlights a class instead of the instance it matched, and one that returns rows but changes nothing).
- The [Privacy Notice](PRIVACY.md) now covers query execution explicitly: query text, the ontology it runs against, and the results all stay on your machine, and the extension queries no remote SPARQL endpoint and resolves no external IRI over the network.
- Packaging fix: the VSIX no longer ships development-only tooling directories. The published package drops from 203 files to 54 (1.75 MB to 1.41 MB).

## [0.2.1] — Fix rendering bug

- fix: package build now includes webview/style.css (graph was invisible)

## [0.2.0] — Schema diagram

- **Schema diagram** (new default view) — a class-centric ER-style diagram: one node per `owl:Class`, one edge per relation, with datatype properties folded into each class instead of drawn as separate nodes. A resolution ladder rescues object properties that only have `owl:inverseOf`, a union/intersection domain, an `owl:Restriction`, or purely instance-level usage, rather than silently dropping them; anything still unresolved is listed as an unattached property instead of vanishing. SKOS-only documents (no `owl:Class` at all) fall back to treating `skos:Concept` as the entity type.
- **Triples view** — the previous raw subject/predicate/object graph, kept behind a toolbar toggle for lower-level debugging.
- **Inspector panel** — click a node or edge to see its name, description, properties, and relations, with instance counts and per-relation cardinality where known. Includes live search, a double-click focus mode, a legend, and entity/relation/property counts.
- **Playground-inspired exploration UX** — the canvas now uses readable color-accented entity cards, a dotted workspace, floating zoom/fit/layout controls, and a keyboard-friendly navigator that searches entities, relations, and properties. The Inspector stays beside wide diagrams, floats above medium-width diagrams, and becomes a dismissible bottom sheet in narrow VS Code editor groups so it never crushes the graph.
- **Write-back from the diagram**: create classes and relations (two-click "Connect" mode), add/rename/retype/**delete** properties, rename any entity or property, and edit descriptions — all via the Inspector, all verified by re-parsing before every write. Deleting a property or an object-property relation removes its entire declaration as one unit; if anything else in the document still references it, a confirmation dialog shows how many places would be left pointing at nothing. Deleting a class, or a `subClassOf`/`skosBroader` edge, isn't offered — those don't fit the same "one self-contained declaration" shape and need a much larger reference check to remove safely.
- **Deterministic icon**, and **relational color**: entities connected in the diagram (by a relation, `subClassOf`, or `skosBroader`) are colored as one hue family, and unrelated parts of the graph get visibly different colors — a rough visual cue for how related two entities are, not just a per-name hash. An `icon`/`color` override is recognized when a document already uses the Ontology-Playground extension predicates, and neither is ever written to the file.
- **Export the diagram as PNG.**
- Japanese localization for the "Create Sample Ontology..." picker's sample names and descriptions (previously always shown in English regardless of VS Code's display language).
- `ontologyViewer.preview.defaultView` setting (`schema` or `triples`) to control which view opens by default.
- Added an original bundled sample, `harbor-market.ttl`, demonstrating `icon`/`color`/`isIdentifier`/`fromEntityId`/`toEntityId`/`cardinality`/`relationshipAttributeOf` extensions.
- Several webview bug fixes carried over from the previous view: the empty-state banner, canvas sizing, and saved-layout restoration are all more robust now, and diagram edge lines use a theme token (`--vscode-charts-lines`) that stays visible in dark themes instead of one tuned for subtle borders.

## [0.1.0] — Initial release

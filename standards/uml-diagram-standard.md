# UML diagram standard

## 1. Purpose and scope

This standard governs selection, modeling, source management, local rendering, and visual acceptance of diagrams used to explain implemented software. It is technology-independent except where PlantUML is the approved source/rendering tool. Not every repository needs a diagram, and not every diagram is UML.

Diagram scope and deliverables require owner approval. This standard does not authorize target-repository changes, tool installation, environment modification, external rendering, or publication.

## 2. Audience and normative terms

The audience includes authors, developers, operators, reviewers, and owners. **MUST / MUST NOT** are mandatory; **SHOULD / SHOULD NOT** are recommended and require documented justification when omitted; **MAY** is optional. Conditional requirements apply when their stated condition holds.

Use the evidence classes in the [documentation standard](documentation-standard.md): Implemented, Partially implemented, Planned, Inferred, and Unknown. State whether behavior was verified by execution or derived by static inspection. The [verification standard](verification-standard.md) defines the verification result classifications and evidence report.

## 3. Select diagrams by question

Select a diagram only when it answers a defined question for an intended audience more clearly than prose or a table. Record its purpose, scope, audience, evidence basis, abstraction level, and material exclusions in a caption, diagram note, or adjacent documentation. The audit and owner-approved deliverable inventory determine which diagrams are needed.

The categories below are supported choices, not mandatory deliverables. System context and architecture block diagrams are useful modeling views but are not UML diagram types. UML component, deployment, sequence, class, activity, state machine, use case, and package diagrams are UML diagrams; use UML notation only where its semantics are intended. A free-form box-and-arrow view must not be labeled as a UML diagram without UML semantics.

## 4. Diagram categories

| Category | Purpose and audience | Required elements and evidence | Common errors | Acceptance |
| --- | --- | --- | --- | --- |
| **System context (non-UML view)** | Show users, external actors/systems, system boundary, and major exchanges to orient owners and users. | Name the system boundary; show evidenced actors and external systems; label meaningful, directional exchanges. Ground participation in entry points, configuration, interfaces, or observed workflows. | Mixing internals with context; treating an unverified integration as active; unlabeled arrows; confusing data stores with people. | A reader can identify what is in scope, who/what interacts with it, and the supported exchange without mistaking the view for an internal design. |
| **System architecture block (non-UML view)** | Summarize major internal components, boundaries, and important relationships for maintainers or reviewers. | Name evidenced major components; explain responsibilities and relationships; identify whether arrows mean static dependency, runtime call, data flow, or another relation. | Calling all arrows “dependencies”; mixing source, runtime, and deployment levels; hiding known violations. | Abstraction is consistent, relationships have defined meaning, and prose/evidence explain important boundaries. |
| **UML component** | Show software components, provided/required interfaces, and dependencies at a selected architectural boundary. | Use component/interface notation and relationship direction according to UML; cite implementation or configuration evidence. | Reversing compile-time dependency to follow runtime calls; treating every class as a component; implying an interface is implemented without evidence. | Component boundary and interface contract are clear; static dependency and runtime invocation are not conflated. |
| **UML deployment** | Show deployed artifacts and their placement in runtime nodes/environments for operators or architects. | Distinguish nodes, execution environments, artifacts, manifestation/deployment relations, and communication paths where present; support topology from deployment configuration or verified environment. | Treating a repository as a deployed artifact; inventing production infrastructure; confusing build hosts with runtime nodes. | Only evidenced deployment topology is shown; development, build, and runtime environments are distinguishable. |
| **UML sequence** | Explain an interaction over time for a concrete scenario. | Show relevant lifelines, ordered messages, alternatives, loops, returns where useful, failures, persistence/external calls, and termination according to observed or statically traced flow. | Impossible order; missing validation/error path that changes the outcome; treating static dependency as a call trace; implying execution verification without a run. | The scenario, participants, order, branches, and evidence basis are clear and consistent with implementation. |
| **UML class** | Explain a focused set of types and their structural relationships for maintainers. | Include relevant entities, value objects, DTOs, interfaces/ports, adapters, services, controllers, presenters, or use cases as justified; show supported attributes/operations and relationships. | Dumping every class; inferring ownership/composition from a reference; modeling identifier fields as associations without evidence; unjustified multiplicities. | The selected boundary answers a concrete question, and each important relationship/multiplicity is evidence-based. |
| **UML activity** | Explain workflow, decisions, parallel work, and completion for a process or use case. | Show actions, control flow, decisions and merges, forks and joins where actually concurrent, alternative/error paths, and termination. Ground actions and guards in implementation or label them inferred. | Using a merge as a join or vice versa; implying parallel execution without evidence; omitted termination or failure behavior. | Control logic and branches match the selected workflow; concurrency is not invented. |
| **UML state machine** | Explain lifecycle states and triggering transitions of an entity or subsystem. | Name meaningful states; show event/guard/action labels as supported; include initial/final states and material transitions. Use state-changing implementation, tests, or verified behavior as evidence. | Treating every field value as a lifecycle state; omitting guards; inventing transition rules; confusing activity steps with states. | State boundary, events, guards, and reachable transitions are coherent and evidence-based. |
| **UML use case** | Summarize externally visible goals and participating actors, often for requirements or user scope. | Define system boundary, actors, goals/use cases, and relationships only where applicable; identify whether goals are implemented, planned, or inferred. | Treating internal functions as user goals; implying planned goals are implemented; misuse of include/extend/generalization. | Goals are actor-centered and status-labeled; relationships have an appropriate UML meaning. |
| **UML package** | Show logical grouping and dependency relationships among packages/namespaces for developers. | Show evidenced package boundaries and dependency direction; explain import/module evidence and any selected grouping. | Treating folders as architecture without checking code; hiding cyclic dependencies; conflating runtime call direction. | Grouping matches the selected namespace/module model, with dependencies supported by source evidence. |

## 5. UML relationship and element semantics

UML notation MUST be used consistently with the relationship it denotes. Label non-UML relationships in an architecture view so readers do not infer stronger semantics than intended.

- **Association / directed association:** Structural link between classifiers, optionally navigable in one or both directions. A reference or data field alone supports only the observed structural fact; it does not prove ownership, lifecycle, or runtime call direction.
- **Dependency:** A usage relationship in which a client depends on a supplier. Arrow direction is client to supplier. Do not reverse it to depict a caller invoking a callee when static dependency points the other way.
- **Generalization:** Inheritance/specialization; arrow points from specific classifier to general classifier. Use only where language/model evidence supports it.
- **Interface realization:** Classifier or component realizes an interface/contract; use only where implementation/configuration supports that contract.
- **Aggregation and composition:** Whole/part associations with distinct shared versus composite ownership/lifecycle meanings. Prefer a plain association unless ownership semantics are evidenced. Do not infer composition from containment syntax or a reference alone.
- **Multiplicity:** Show cardinality only when supported by type constraints, validation, schema, or observed contract. Unknown cardinality should be omitted or explicitly marked unknown, not guessed.
- **Interfaces, components, packages:** Represent declared or evidenced contracts, replaceable/component boundaries, and logical groupings respectively. Do not treat a naming convention as proof of an implemented boundary.
- **Nodes and execution environments:** Deployment targets and software runtime containers, not merely source folders or build jobs.
- **Artifacts and manifestation:** A deployed/buildable artifact and the model element it manifests. A repository, source file, package, and executable artifact are distinct unless evidence establishes their relation.
- **Deployment relationship and communication path:** Show placement of artifacts and evidenced communication paths between nodes; do not invent network topology or production locations.
- **Lifelines and messages:** Participants and ordered interactions in a sequence scenario; messages must reflect a plausible implemented operation or be labeled as intended/inferred.
- **Activity actions, decisions, merges, forks, joins:** Actions represent work; decisions branch by guards; merges reunite alternatives; forks split parallel flows; joins synchronize flows. Do not use forks/joins for merely sequential code.
- **State transitions:** Transitions connect lifecycle states and are triggered by evidenced events/guards/actions. Do not conflate a state with an activity or arbitrary attribute value.

Identifier fields MUST NOT be converted to object associations without evidence of a navigable relationship. Static imports, interface realizations, dependency injection/composition, runtime calls, data flows, and deployment relations MUST be differentiated. If Clean Architecture or another named style is present, represent implemented dependency direction faithfully, including violations; diagrams MUST NOT “correct” the implementation. Do not claim a style based only on partial resemblance.

## 6. Deployment and behavior accuracy

Deployment views MUST distinguish development environments, source repositories, build environments, runtime environments, deployed artifacts, physical devices, external services, databases, and network paths as applicable. Only observed, configured, documented, or owner-confirmed infrastructure may be represented as existing deployment. Label planned deployment separately. A source repository MUST NOT be drawn as a deployed executable artifact without justification.

Behavioral views MUST show the selected scenario or lifecycle, significant participants, actual order, material decisions and alternatives, validation, iteration, error handling, persistence/external interactions, and termination conditions as applicable. Static inspection may support a traced path but MUST NOT be described as verified execution. Include only behavior within scope and distinguish missing or unknown branches.

Class diagrams SHOULD be focused on an architectural or domain boundary. Avoid indiscriminate all-class diagrams. Select relevant entities, value objects, DTOs, interfaces, ports, adapters, services, controllers, presenters, and use cases only when they answer the stated question.

## 7. PlantUML source conventions

When PlantUML is used:

- Store readable, editable `.puml` source with the corresponding `.svg` output in the approved repository location. Filenames SHOULD be lowercase and hyphen-separated, for example `request-lifecycle.puml` and `request-lifecycle.svg`.
- Give each diagram a descriptive title and stable, meaningful aliases. Use consistent repository terminology and capitalization. Keep source formatting and layout directives readable; use comments for material scope or notation choices.
- Keep one primary question and a coherent abstraction level per diagram. Split dense diagrams instead of shrinking text or adding unrelated detail.
- Avoid remote includes, remote themes, and externally hosted images/assets by default. Any external resource requires explicit review for network dependence, confidentiality, and reproducibility and owner approval.
- Preserve editable source. Other source formats require documented justification and owner approval.

## 8. Local validation and rendering

For an approved PlantUML diagram set, verification MUST be performed locally in an authorized environment. Report the PlantUML version and Java version. Where the diagram type uses Graphviz, verify Graphviz availability and the executable/version actually used by PlantUML; the shell-resolved `dot` may differ. Explicitly select the intended Graphviz executable when necessary, using an already available authorized configuration. This requirement does not authorize installation, downloads, PATH changes, or persistent environment modification.

The initial validated PlantUML baseline reported by the owner is PlantUML `1.2026.10`, with the JAR at `%LOCALAPPDATA%\Tools\PlantUML\1.2026.10\plantuml.jar` and reported checksum `e9bc9e6b2eb715e8c0c929f3dcb5fc1923be13f37599b09c293c66d354e88686`. The Phase 1 session verified this version and checksum, but PlantUML's `-testdot` reported Graphviz `2.44.1` while the shell-resolved `dot` was `13.1.2`. This discrepancy is a reproducibility consideration, not a resolved environment change. Do not assume that the shell's `dot` is the one PlantUML invokes. Supported version ranges remain subject to validation.

For each rendering, authors MUST:

1. Record the tool versions and the Graphviz executable/version actually used where required.
2. Run PlantUML syntax validation and record its result.
3. Render the approved source to SVG locally.
4. Verify that each expected output exists, is nonempty, parses as XML/SVG, and has no renderer error-diagram marker or obvious error content.
5. Inspect source and generated output for unexpected remote resources or embedded sensitive values.
6. Visually inspect every rendered diagram and record the result and viewer/method where material. If the executing agent cannot inspect the final SVG directly, the owner MAY inspect the actual SVG and provide explicit visual acceptance naming each file and its SHA-256. Recompute the local hash and confirm it matches before recording owner-assisted visual PASS.

Automated SVG structure checks, PNG-proxy visual review, and owner-assisted inspection of the actual SVG are distinct results. A PNG proxy does not establish visual acceptance of the SVG. Without matching owner confirmation, direct SVG visual review remains BLOCKED or NOT RUN. Successful syntax validation and file generation do not prove semantic correctness or visual acceptability. If local rendering or visual inspection is blocked, report the applicable result under the verification standard; do not report acceptance as passed.

## 9. Readability and accessibility

An accepted diagram MUST have legible text at its intended viewing size, a clear reading direction/layout, meaningful groupings, nonoverlapping labels and elements, and relationship labels where meaning is not self-evident. Use consistent naming, restrained color, adequate contrast, and no color-only distinction for essential meaning. Keep crossings and routing complexity low where practical; decompose diagrams that remain difficult to read.

Visual acceptance is separate from successful rendering. A reviewer MUST check dimensions, cropping, legibility, grouping, crossings, contrast, labels, and alignment with the stated question. If visual inspection cannot be performed, disclose the limitation and leave visual acceptance unverified.

## 10. Documentation integration and acceptance

Embed a diagram in Markdown when it directly supports the surrounding explanation and remains practical to view; otherwise link it with a descriptive caption and purpose. Use valid relative links to both source and rendered output where both are retained. Explain audience, scope, evidence basis, and material exclusions adjacent to the diagram.

Descriptions, `.puml` source, `.svg` output, and architecture prose MUST agree in names, boundaries, status, and relationships. Update all affected copies when a diagram changes. Acceptance requires an owner-approved diagram inventory, evidence-based semantics, successful syntax and rendering checks (or explicit limitations), valid integration links, and visual review or a clearly recorded exception. See the [verification standard](verification-standard.md) and [owner acceptance checklist](owner-acceptance-checklist.md).

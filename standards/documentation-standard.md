# Documentation standard

## 1. Purpose and scope

This standard defines how to plan, produce, and maintain technical documentation for software repositories. It applies across languages, platforms, architectures, and repository sizes, including scripts, libraries, desktop and web applications, data systems, services, multi-component systems, portfolios, embedded software, and firmware.

Requirements are proportional to functional and architectural complexity, risk, intended audience, and documentation objectives. This standard does not prescribe a technology stack or architectural style and does not authorize changes to a target repository.

## 2. Audience and related standards

The audience includes repository owners, developers, maintainers, auditors, technical writers, and AI-assisted development tools.

- This standard governs documentation scope, content, evidence, and maintenance.
- [UML diagram standard](uml-diagram-standard.md) governs diagram selection, semantics, source, rendering, and visual acceptance.
- [Verification standard](verification-standard.md) governs verification methods, evidence, reporting, and Git integrity checks.
- [Owner acceptance checklist](owner-acceptance-checklist.md) provides the owner-facing approval gates and acceptance record.

Applicable owner authorization and repository instructions take precedence. Toolkit governance applies next, followed by these documentation and UML requirements, verification requirements, and workflow prompts. A prompt does not override a standard or grant authorization. If applicable instructions conflict, work must pause for owner clarification.

## 3. Normative terms

- **MUST / MUST NOT:** mandatory requirement or prohibition.
- **SHOULD / SHOULD NOT:** recommended practice. An exception requires a documented reason and, where it affects scope, risk, confidentiality, or owner work, owner approval.
- **MAY:** optional practice.

Requirements are conditional only where their condition is stated. A profile is a planning aid; it does not by itself require every listed artifact.

## 4. Evidence-based documentation

### 4.1 Sources and method

The implemented repository is the primary source of truth for claims about current software behavior. A documentation effort MUST inspect relevant source code, configuration, dependency manifests, tests, existing documentation, and available runtime entry points. It MUST trace representative runtime workflows to the extent permitted by the approved scope and safe execution conditions.

Architecture, interface, dependency, deployment, and behavior claims MUST be traceable to concrete evidence such as a path and symbol, configuration key, dependency declaration, test, command result, or observed interaction. The evidence reference SHOULD identify the exact file, symbol, section, or command result. A broad directory reference alone is insufficient for a consequential claim.

Static inspection and execution are different kinds of evidence. Documentation MUST say whether behavior was observed by execution or inferred from source, tests, configuration, or existing documents. A test's existence does not prove that it passes; a passing test does not establish behavior outside its coverage.

### 4.2 Evidence classifications

Apply the following classifications consistently to material claims, findings, and workflow descriptions. A document MAY define a compact legend and classify sections or statements together when the boundary is unambiguous.

| Classification | Meaning | Required treatment |
| --- | --- | --- |
| **Implemented** | The repository contains code or configuration implementing the capability. | Identify implementation evidence. State separately whether it was executed or tested. |
| **Partially implemented** | Some behavior exists, while a material part is absent, incomplete, disabled, or not connected. | Describe implemented and missing portions and cite evidence for each. |
| **Planned** | A future capability is explicitly documented or approved but is not implemented. | Identify it as future intent and cite its plan or approval where available. Do not describe it as current behavior. |
| **Inferred** | A conclusion follows from indirect or incomplete evidence, not direct observation or an explicit design record. | Label the inference, explain its basis, and state uncertainty. Do not present inferred rationale as fact. |
| **Unknown** | Available evidence is insufficient, contradictory, inaccessible, or not checked. | State what is unknown and, when useful, what evidence would resolve it. Do not fill the gap with an assumption. |

“Verified execution” is an evidence qualifier, not a synonym for Implemented. Use it only when a command, test, or workflow was run under the stated conditions and its result was observed. Record the environment and scope when they materially limit the result. Static evidence does not become runtime verification by being detailed.

### 4.3 Contradictions, limitations, and rationale

When code, configuration, tests, and existing documentation disagree, the author MUST identify the conflict, inspect the relevant evidence, and report unresolved ambiguity as Unknown. Current implementation is generally authoritative for what runs; an approved specification may describe intended behavior but MUST be labeled as intent when implementation differs.

Documentation MUST NOT invent functionality, architecture, operational steps, deployment infrastructure, security properties, or design rationale. A reason or decision may be stated as fact only when supported by a decision record, code comment, owner confirmation, or other direct evidence. Otherwise label it Inferred or Unknown. Limitations, unsupported paths, failed checks, and unverified procedures MUST be stated plainly where relevant to user decisions.

## 5. Select a documentation profile

During the repository audit, propose a profile using functional complexity, architectural complexity, number of components and integrations, deployment complexity, operational risk, intended audiences, maintenance needs, and any owner-approved portfolio objective. The profile and deliverables MUST be justified and approved by the owner. A higher profile signals depth, not an automatic checklist of all documents or diagrams.

### Profile 1 — Utility or small script

Typical examples are a single-purpose script, small command-line utility, or simple data transformation. The typical baseline is a useful `README.md`, concise operational instructions when users need them, and a repository audit record for an authorized audit. `AGENTS.md`, architecture documentation, developer guidance, and diagrams are conditional: include them only when instructions, risk, maintenance, or architectural questions justify them.

### Profile 2 — Application or reusable component

Typical examples are a web or desktop application, reusable library, analytics application, or repository with multiple software layers or integrations. The typical baseline is `README.md`, `AGENTS.md` where durable agent instructions are useful or already established, an operational runbook when the software is run or deployed, architecture documentation, and an audit record for an authorized audit. A developer guide and structural or behavioral diagrams are added where they answer real maintenance questions.

### Profile 3 — Complex system or portfolio-grade project

Typical examples are multi-component systems, software with substantial external integrations, complex domain models, or an owner-selected professional portfolio project. A typical set includes a comprehensive `README.md`, applicable `AGENTS.md`, detailed runbook, architecture documentation, developer guide, and audit record. Context, structural, deployment, and behavioral diagrams and additional focused documents are selected where complexity, risk, audience, or portfolio objectives justify them.

“Portfolio-grade” is an owner-selected presentation objective, not a claim of certification or external quality compliance. It does not justify unsupported claims or unnecessary artifacts.

## 6. Repository documentation structure

The following is a recommended starting point, not a required restructuring:

```text
repository-root/
    README.md
    AGENTS.md
    docs/
        architecture.md
        runbook.md
        developer-guide.md
        repository-audit.md
        diagrams/
            <diagram-name>.puml
            <diagram-name>.svg
```

Use existing repository conventions where they are clear and owner-approved. Existing locations, names, and useful content SHOULD be preserved. Do not create duplicate documents or move content solely to match this example. A repository MAY use a different source format or directory structure when justified and approved.

## 7. Document-specific requirements

### 7.1 README.md

**Purpose and audience:** Entry point for users, maintainers, evaluators, and contributors. It MUST identify the project and its supported purpose without assuming that a reader already knows the repository.

It MUST cover, as applicable: project purpose; implemented capabilities and important limits; technology stack; prerequisites; quick-start or installation/use instructions; architecture summary; links to supporting documentation; and known limitations. Distinguish current capabilities from planned ones. Commands MUST be supported by implementation evidence or explicitly labeled unverified. Configuration examples MUST use safe sample values and MUST NOT expose secrets.

**Acceptance:** A reader can determine what the software does, whether it fits their need, what is required to start, where detailed guidance lives, and which limitations matter. Links and commands have been checked to the extent stated in the verification report.

### 7.2 AGENTS.md

**Purpose and audience:** Durable repository-specific instructions for AI-assisted development. It SHOULD state repository purpose and boundaries, applicable architecture constraints, development conventions, expected verification, confidentiality rules, approval and Git restrictions, and documentation maintenance expectations, as applicable.

Existing valid instructions MUST be preserved. New instructions MUST be consistent with owner authorization and repository policies and MUST NOT imply permission to modify other repositories, install tools, access production systems, or perform Git operations. Instructions should be specific enough to guide work and avoid duplicating transient task requests.

**Acceptance:** Instructions are accurate for the repository, actionable, nonconflicting, and do not grant authority beyond the owner-approved scope.

### 7.3 Architecture documentation

**Purpose and audience:** Explain system boundaries and the parts, relationships, and runtime or deployment concerns needed by maintainers and reviewers. Include, as evidenced and relevant: system context; architecture style (or state that no style is established); components and responsibilities; interfaces and dependency direction; runtime behavior and data flows; persistence; external integrations; deployment; security considerations; and architectural limitations.

Separate observed implementation from intended architecture. Cite evidence for important relationships and state known deviations, uncertainty, and unsupported views. Avoid asserting a named architecture merely because a few familiar patterns appear.

**Acceptance:** Scope and abstraction are clear; claims reflect implementation or are explicitly labeled as intent/inference; diagrams, where used, agree with prose and evidence; material limitations and deviations are visible.

### 7.4 Operational runbook

**Purpose and audience:** Help an authorized operator perform supported lifecycle tasks. Include prerequisites, environment setup, installation, configuration, startup, shutdown, verification, troubleshooting, recovery, and deployment as applicable. Identify permission requirements, data impact, external services, and environment-specific variation where material.

Every procedure MUST be classified as verified execution or unverified/static-derived guidance. Commands MUST be checked for target, side effects, prerequisites, and safe example values. Do not instruct readers to use production credentials in examples. Mark unavailable, destructive, or owner-dependent procedures clearly; do not invent recovery or deployment steps.

**Acceptance:** A suitably authorized reader can follow supported procedures with stated prerequisites and understand their limits and side effects. Unverified steps are conspicuously labeled.

### 7.5 Developer guide

**Purpose and audience:** Onboard developers and support safe maintenance. Include development environment, repository organization, component responsibilities, conventions, testing and verification, extension points, architectural constraints, and documentation maintenance as applicable.

Document the actual supported workflow. Identify unverified setup commands, environment assumptions, generated files, and unsafe operations. Do not prescribe a new architecture or development stack absent approval.

**Acceptance:** A maintainer can locate key code, understand how pieces relate, and identify how to make and verify an appropriately scoped change.

### 7.6 Repository audit record

**Purpose and audience:** Preserve the evidence and scope underlying documentation recommendations for the owner and future maintainers. Include audit date, repository identity and root, branch, HEAD commit or absence of commits, working-tree and staged state, scope, exclusions, methodology, evidence sources, findings, documentation gaps, risks, limitations, and owner decisions. Record tool and execution context where relevant.

Do not copy secrets or confidential data into the record. Describe sensitive findings without values. Distinguish observations, inferences, and owner-reported facts. An audit record is a point-in-time record and SHOULD be dated and tied to a revision/state.

**Acceptance:** Another reviewer can understand what was inspected, what was not, what evidence supports the findings, the repository state at audit time, and which decisions belong to the owner.

## 8. Preserve existing documentation and audit history

An audit MUST inventory existing documentation and assess its usefulness, accuracy, coverage, and contradictions. Preserve accurate and useful material; link to it where appropriate; consolidate only when this reduces duplication without losing necessary context. Identify stale statements and conflicting guidance.

Replacing, deleting, renaming, or substantially restructuring existing documentation requires explicit owner approval. Do not overwrite owner changes or silently discard history. For changes made during an approved scope, preserve the original audit findings as a historical account. Add a separate post-audit resolution section or dated follow-up record for later status.

Use these resolution statuses consistently: **Resolved**, **Partially resolved**, **Outstanding**, **Deferred**, **Not applicable**, and **Requires owner decision**. Record status date, evidence, and any remaining work. Do not rewrite an original finding to imply a deficiency never existed.

## 9. Confidentiality and security

Documentation, diagrams, examples, and diagnostic excerpts MUST NOT disclose credentials, authentication tokens, private keys, API secrets, personal information, financial records, patient or clinical information, confidential customer information, or proprietary operational details.

When documenting a security concern, describe the affected component or risk at the least sensitive useful level. Redact values and identifiers; use synthetic examples that cannot be mistaken for live credentials. Do not reproduce secret-bearing command output or configuration. Limit access to sensitive audit material according to owner direction; this standard does not establish a separate secret-storage system.

Finding a credential or security weakness does not authorize rotation, deletion, history rewriting, code remediation, or access to external systems. Report it through the owner-approved channel and pause any action requiring additional authority.

## 10. Documentation maintenance

Within an approved implementation scope, documentation MUST be reviewed and updated when a change affects documented functionality, public interfaces, architecture or dependency direction, dependencies, configuration, deployment, runtime workflows, tests or verification procedures, or operational requirements. The implementation change review SHOULD include the related documentation impact.

Documentation changes must remain within approved scope. If behavior changes but corresponding documentation cannot be updated in the same scope, record the gap and obtain an owner decision about timing. Recheck links, commands, evidence references, diagrams, and version-specific statements affected by the change. Remove or mark obsolete guidance only with appropriate approval.

## 11. Exceptions and acceptance

An exception MUST identify the requirement, affected content, reason, risk or reader impact, compensating treatment, and owner decision where approval is required. An exception cannot waive confidentiality, grant operational authorization, or override applicable repository instructions. Unresolved blocking ambiguity requires stopping the affected work and asking the owner.

A document set is acceptable when its selected profile and scope have owner approval; required claims have appropriate evidence classifications; document-specific acceptance criteria are met; existing useful content and historical findings are preserved; confidentiality checks have been performed with limitations stated; and verification is reported under the [verification standard](verification-standard.md). The owner records acceptance using the [owner checklist](owner-acceptance-checklist.md).

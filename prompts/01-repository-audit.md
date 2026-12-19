# Master Prompt 01 — Read-only repository audit

## Purpose

Audit a software repository without changing it. Establish evidence about implemented functionality, architecture, runtime workflows, operations, current documentation, risks, and documentation gaps. Recommend a justified documentation profile and deliverable scope for owner review.

This prompt applies across languages, frameworks, architectures, repository sizes, and operating environments. It does not assume a particular technology or architecture. It is a workflow prompt, not authorization by itself.

## Inputs

Supply the parameters below in the invocation. An omitted required value or an unresolved ambiguity is a stop condition. A discoverable value may be read from the repository, but must be reported for owner confirmation when it affects identity, scope, or safety.

| Parameter | Requirement | Use |
| --- | --- | --- |
| `TOOLKIT_ROOT` | **Required, human-supplied.** | Absolute path to the toolkit checkout whose standards govern this audit. |
| `TARGET_REPOSITORY_ROOT` | **Required, human-supplied.** | Absolute path to the target repository. |
| `EXPECTED_BRANCH` | Optional assertion. | Expected target branch; discover the actual branch and stop if a supplied expectation differs. |
| `EXPECTED_HEAD` | Optional assertion. | Expected target commit or an explicit no-commits state; discover actual HEAD and stop if a supplied expectation differs. |
| `DOCUMENTATION_OBJECTIVE` | Optional; recommended. | Owner's purpose for this audit or documentation work. Ask if the objective is necessary to scope the audit and cannot be inferred safely. |
| Intended audience, portfolio objective, operational priorities, known concerns, confidentiality restrictions | Optional human-supplied context. | Treat as owner input; do not turn an objective into an implementation claim. |
| `APPROVED_DOCUMENTATION_PROFILE` | Optional owner preference, not an approval. | Profile 1, 2, or 3 preference to consider. Recommend and justify the profile independently; Gate 1 approval is still required. |
| `APPROVED_DOCUMENTATION_SCOPE` | Not an audit input. | Prompt 01 proposes a scope. Owner approval occurs after the audit. |
| `AUDIT_REPORT`, `VERIFICATION_REPORT`, `APPROVED_FILE_INVENTORY`, `APPROVED_COMMIT_MESSAGE` | Not applicable. | These belong to later workflows. |
| `OWNER_AUTHORIZATION` | **Required, human-supplied.** | Explicit authorization for a read-only audit of this target and stated scope. It does not authorize execution, documentation changes, testing, or Git mutations. |

These names are human-supplied workflow labels, not executable configuration variables.

## Required toolkit references

Read and confirm access to:

- `AGENTS.md`
- `README.md`
- `docs/project-roadmap.md`
- `docs/runbook.md`
- `docs/toolchain.md`
- `docs/lessons-learned.md`
- `standards/documentation-standard.md`
- `standards/uml-diagram-standard.md`
- `standards/verification-standard.md`
- `standards/owner-acceptance-checklist.md`

The four standards define requirements; this prompt operationalizes the read-only audit. If any required reference is missing or inaccessible, stop and report which one. Do not substitute generic practices for unavailable toolkit standards.

## Authority and repository boundaries

- Treat `TOOLKIT_ROOT` as a read-only reference. Do not modify it or store target-specific material there.
- Work only within `TARGET_REPOSITORY_ROOT` for read-only inspection. Do not access unrelated repositories.
- Confirm both roots resolve unambiguously and are distinct, non-overlapping repository roots. If either path is missing, ambiguous, the same as the other, or nested within the other, stop and ask the owner.
- Target-specific documentation belongs in the target repository only after a later owner-approved generation scope.
- Audit authorization permits inspection only. Do not write, delete, rename, stage, commit, stash, reset, switch branches, push, or publish.
- Do not install or download tools, alter configuration, modify PATH or persistent environment variables, launch an application, run tests, or execute operational workflows under this prompt.
- Do not inspect or reproduce secret values. If a potential secret is encountered, avoid including it in output; describe location and risk only as safely as possible and request owner direction for any action.
- Do not perform technical remediation. Do not treat these instructions as permission to modify any target repository.

## Preconditions and baseline

1. Confirm the owner supplied `OWNER_AUTHORIZATION` for read-only auditing of this target.
2. Confirm `TOOLKIT_ROOT` and `TARGET_REPOSITORY_ROOT` and load all required references.
3. Discover root instructions and scoped `AGENTS.md`/equivalent instructions that apply to inspected paths. Read them before further inspection without traversing irrelevant generated trees. If they conflict with toolkit requirements or authorization, pause and ask the owner.
4. Verify the target repository identity and root. Do not follow ambiguous links or inspect sibling repositories.
5. Record branch, HEAD commit or absence of commits, remotes where relevant, tracked modifications, untracked files, and staged index. Do not expose credentials contained in remote configuration; report only safe repository identity information.
6. Compare supplied `EXPECTED_BRANCH` and `EXPECTED_HEAD` to discovered state. Stop on mismatch until the owner confirms a revised baseline.
7. Inventory existing documentation and note owner modifications in or near proposed documentation paths. Preserve their state.
8. Record audit date, toolkit reference version/commit where available, target identity, and baseline before assessing content.

Do not automatically revert, stash, reset, overwrite, delete, or otherwise change existing owner work. If state or ownership is unclear, stop before further inspection that could expose unrelated material.

## Read-only assessment

Inspect only material relevant to the approved audit. Exclude generated dependencies, virtual environments, caches, build artifacts, and vendored output from general source analysis unless a specific question requires them. Do not follow symlinks or repository references outside the target root without owner approval.

### Repository inventory

Assess applicable directory structure, languages, source files, frameworks, dependency manifests, package metadata, entry points, configuration, resources, tests (inspect only), build and deployment instructions, integrations, and existing documentation. Identify generated or excluded areas and why they were excluded. Do not install dependencies or execute project commands.

Within the relevant documentation scope only, identify existing ignored documentation using metadata (relative path, file type, size/date, and SHA-256 where safe); do not read or reproduce its contents. Limit discovery to documentation roots already identified in the inventory and documentation-like paths/formats; do not run a repository-wide ignored-file inventory or enumerate unrelated ignored files. For each existing or proposed documentation path, check Git tracking eligibility (for example, with `git check-ignore -v -- <path>`) and identify the applicable root/nested `.gitignore`, repository-local exclude, or configured global ignore rule where reported by Git. Report restrictions before Gate 1. Preserve ignored documentation. If a proposed output is ignored, request owner guidance; never modify `.gitignore` or force-add it under this audit.

### Functional assessment

Identify repository purpose, evidenced users, implemented capabilities, inputs/outputs, significant workflows, transformations, validation, error handling, persistence, authentication/authorization, external interactions, limitations, and partial/planned features as applicable. Trace representative workflows statically through entry points, calls, data exchange, decisions, persistence, and outputs. Do not present static tracing as verified execution.

Apply evidence classes from the documentation standard: **Implemented**, **Partially implemented**, **Planned**, **Inferred**, and **Unknown**. Cite material claims to concrete paths and symbols, configuration, manifests, tests, or existing records. Distinguish owner-reported claims from repository evidence. Identify contradictions and unresolved evidence gaps.

### Architectural assessment

Assess observed system boundaries, components and responsibilities, interfaces, dependency direction, composition, runtime interactions, data models, persistence, external integrations, configuration/security boundaries, deployment evidence, and limitations. Do not assume a particular style. Name a recognized style only when evidence supports it; state deviations without correcting them. Distinguish source dependencies, interface realizations, runtime calls/data flows, and deployment relationships.

### Operational assessment

Identify evidenced environments, runtime requirements, installation/dependency management, configuration, startup, testing, build, and deployment procedures and risks. Mark commands as documented but unverified; no command is executed in this prompt. Do not invent recovery, production, or deployment procedures.

### Existing documentation and gaps

Inventory README, agent instructions, architecture/runbook/developer material, audit records, diagrams, and other relevant documents, including scoped ignored documentation by metadata only. Assess accuracy, usefulness, audience, links, freshness, conflicts, coverage, and owner changes. Recommend preserving useful content. Identify gaps and stale claims without modifying or replacing anything. Separate documentation gaps from technical defects and proposed remediation.

### Profile and proposed scope

Recommend Profile 1 (utility/small script), Profile 2 (application/reusable component), or Profile 3 (complex system/portfolio-grade project) under the documentation standard. Justify selection by functional and architectural complexity, components/integrations, deployment, operational risk, audiences, maintenance, and owner portfolio objectives.

Propose an exact document inventory with purpose, audience, location, rationale, and Git tracking eligibility for each path. Identify applicable ignore rules and restrictions before requesting Gate 1. If a tracking-policy change may be needed, describe the restriction and request owner guidance; do not propose an automatic `.gitignore` edit or force-add. Propose only diagrams that answer a defined question; identify category, question, audience, evidence, abstraction, and exclusions for each. Do not require every supported diagram type. Propose a verification plan with applicable categories, safe methods, test/toolchain prerequisites, and activities that are unavailable or blocked. Do not conduct the verification plan here.

## Required audit report

Return the audit report in the conversation. Do not write it to the target repository, toolkit, or another local file under this read-only prompt. If the owner needs a persistent report file, stop and request a separately authorized workflow. Include:

1. Executive summary.
2. Target repository identity and baseline: root, branch, HEAD/no-commits, working tree, staged index, and relevant remote identity.
3. Toolkit reference identity/version or commit if available; if no commit exists, say so and identify the standards read.
4. Audit scope, exclusions, method, date, and static-only execution limits.
5. Repository inventory.
6. Functional assessment with evidence classifications and source references.
7. Architectural assessment with evidence references and known deviations.
8. Runtime workflow traces, explicitly marked static inspection or verified execution (this prompt performs no execution).
9. Operational assessment and unverified procedures.
10. Existing documentation inventory, including relevant ignored-document metadata and preservation considerations.
11. Documentation gaps, contradictions, technical observations, and risks, kept distinct.
12. Recommended profile and rationale.
13. Proposed document and diagram inventories, each with purpose and Git tracking eligibility; identify applicable ignore restrictions before Gate 1.
14. Proposed verification plan and safety/toolchain limitations.
15. Decisions, assumptions, unknowns, limitations, and owner questions.
16. Final integrity statement confirming no changes, execution, or Git mutations occurred.
17. Gate 1 decision requested: owner approval, rejection, or deferral of the exact profile, scope, files, diagrams, and verification plan.

## Handoff record

End with a compact handoff record. It is evidence for a new session, not authorization by itself.

```text
Target repository name and identity:
TARGET_REPOSITORY_ROOT:
Toolkit root and reference version/commit (or no commit), standards read:
Audit date:
Target branch:
Target HEAD (or no commits):
Working-tree baseline (tracked changes, untracked files, staged files):
Documentation profile recommended and rationale:
Proposed documentation inventory:
Tracking eligibility and applicable ignore restrictions:
Relevant ignored documentation metadata baseline (scoped only):
Proposed diagram inventory:
Proposed verification scope:
Verification results: NOT RUN (audit-only); known prerequisites/limits:
Known limitations and outstanding risks:
Owner Gate 1 authorization/decision and exact approved scope (or pending):
Authorized next action: STOP; await Gate 1 decision
```

## Acceptance criteria

The audit is complete only when the target and toolkit references are identified, the read-only baseline and exclusions are recorded, material findings are evidence-referenced and classified, existing documentation is inventoried, a profile and exact proposed scope are justified, a safe verification plan is proposed, and the handoff explicitly requests the owner's Gate 1 decision. Any inaccessible evidence or incomplete check must be reported as Unknown or NOT RUN/BLOCKED as appropriate. Completion of the audit does not mean the proposed scope is approved.

## Stop condition

Deliver the audit report and handoff, then stop. Do not create any repository files or documentation artifacts. Await explicit Gate 1 owner approval before Prompt 02. The presence of an audit report does not authorize documentation generation.

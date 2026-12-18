# Operational runbook

## Purpose and current status

This runbook describes the intended use of the toolkit as a read-only reference while documenting a separate target repository. Phases 1, 2, and 3 are accepted. The master prompts have not been validated on a target repository, and automation scripts do not exist. Do not treat a standard or prompt as authorization to modify a target repository.

## Local setup and prerequisites

1. Clone the toolkit repository or open the existing local checkout.
2. Confirm the repository root, current branch, origin, working tree, and staged index before editing toolkit files.
3. Use Git and a Markdown editor or AI-assisted development environment. Diagram work in a target repository may also require Java, PlantUML, Graphviz, and an SVG viewer; see [toolchain.md](toolchain.md) for reported and verified environment details.
4. No application runtime, Python environment, package installation, or network rendering service is required by this Phase 1 toolkit.

## Intended target-repository workflow

### 1. Establish explicit paths and boundaries

Before work, identify the absolute local path of the toolkit and the separate target repository. Confirm the selected target with its owner. State both paths explicitly to the AI-assisted environment. The toolkit is a reference; target-specific documentation belongs in the target repository.

Record the target branch and working-tree state. Preserve all pre-existing tracked modifications and untracked files. If the target's state differs from the owner's reported baseline or creates uncertainty about file ownership, pause and report it before making changes.

### 2. Audit read-only

The intended audit inspects source, configuration, dependency declarations, tests, existing documentation, and available runtime entry points without modifying the target. Record evidence for implemented behavior and distinguish it from partial, planned, inferred, or unknown behavior. Assess actual architecture rather than assuming a style. Identify documentation gaps and propose a justified documentation profile and deliverable scope. See the [documentation standard](../standards/documentation-standard.md) and [verification standard](../standards/verification-standard.md).

Use the accepted [`prompts/01-repository-audit.md`](../prompts/01-repository-audit.md) with explicit read-only audit authorization. It returns a proposed profile, document/diagram inventory, and verification plan. It creates no files and ends at Gate 1. This prompt has not been pilot-validated.

### 3. Obtain scope approval

Present proposed documents, diagrams, evidence sources, and exclusions to the owner. Do not generate or change target documentation until the owner approves the scope. Approval of toolkit guidance alone does not authorize modifying a target repository.

### 4. Generate and verify documentation

After Gate 1 scope approval, use [`prompts/02-documentation-generation.md`](../prompts/02-documentation-generation.md) in a new or current Codex session, providing the accepted audit report, exact approved scope, and explicit authorization. It applies the [documentation standard](../standards/documentation-standard.md), [UML diagram standard](../standards/uml-diagram-standard.md), and [verification standard](../standards/verification-standard.md). Retain editable diagram sources with rendered outputs. Run regression checks only when explicitly in scope, safe, and authorized. Separate documentation work from technical remediation.

The prompt is procedural guidance, not automation. It reports verification and stops for Gate 2 acceptance and explicit local commit authorization.

### 5. Obtain acceptance and commit documentation only

Review the documentation and verification results using the [owner acceptance checklist](../standards/owner-acceptance-checklist.md). Use [`prompts/03-documentation-commit.md`](../prompts/03-documentation-commit.md) only after explicit Gate 2 acceptance and Gate 3 local commit authorization, supplying the accepted reports, exact inventory, and commit message. Push or publish requires separate authorization.

No commit is authorized by this runbook. The commit prompt has not been pilot-validated and does not authorize a remote operation.

## Troubleshooting

- **Unexpected target changes:** Stop before writing. Record status and diffs; preserve all existing modifications and untracked files.
- **Unclear behavior or architecture:** Mark it unverified, gather more repository evidence, and ask the owner rather than filling gaps with assumptions.
- **Diagram syntax or rendering failure:** Keep source, capture the local error, check tool availability and compatibility, and do not use an external renderer for confidential diagrams.
- **Broken links or stale claims:** Trace them to the cited repository evidence and correct or qualify them before acceptance.
- **Missing tool or permission:** Record the limitation and request the appropriate owner decision. Do not install tools or expand access on assumption.
- **Scope changes during work:** Pause affected changes, present the new scope, and obtain owner approval.

## Current limitations

The accepted standards and Phase 3 prompts are available, but the prompts have not been pilot-validated. There is no PlantUML renderer or repository assessment utility. Toolchain verification is environment-specific and may be constrained by the available shell or filesystem. This runbook does not claim end-to-end readiness or validation.

## Invoking prompts in separate sessions

Use a separate Codex session for the target repository and provide the toolkit and target roots explicitly. The toolkit remains a read-only reference; it need not be copied into the target repository. The session may require explicit filesystem access to the toolkit path. If access is unavailable, stop and request access rather than copying standards elsewhere or substituting generic guidance.

Each prompt is designed for a new session. Pass the previous prompt's complete handoff report and the owner's explicit decision. Prompt 02 requires Gate 1 approval and the accepted audit report. Prompt 03 requires the accepted verification report, Gate 2 documentation acceptance, Gate 3 local commit authorization, exact approved paths, and commit message. Reconfirm repository state in every session; handoff information does not override a changed branch, HEAD, index, working tree, or source evidence.

Copy-ready examples and parameter details are in [`prompts/README.md`](../prompts/README.md). The prompts are accepted Phase 3 deliverables; Phase 4 pilot validation is still required before claiming repeatable operational effectiveness.

# Master prompts

The three accepted Phase 3 prompts operationalize the accepted standards. They are designed for separate Codex sessions and different target repositories. They have not been pilot-validated against a target repository. They do not grant authorization by themselves.

## Before invocation

Use a Codex session opened for the target repository and provide both absolute repository roots. `TOOLKIT_ROOT` is a read-only reference; target-specific outputs belong in `TARGET_REPOSITORY_ROOT`. Do not copy this toolkit into the target repository, use a Git submodule, install a package, or create a symbolic link. The environment may require explicit filesystem permission to read the toolkit. If it cannot access the toolkit, stop and request access rather than substituting generic practices.

Each prompt independently requires the applicable standards and repository instructions to be read. In a new session, provide the complete previous report/handoff and owner decision; do not assume conversation history. Each prompt rechecks the target baseline. A changed branch, HEAD, staged index, working tree, or relevant source may invalidate prior evidence or approval.

## Invocation parameters

Values below are human-supplied workflow inputs, not executable configuration variables.

| Parameter | Audit (01) | Generate/verify (02) | Commit (03) |
| --- | --- | --- | --- |
| `TOOLKIT_ROOT` | Required | Required | Required |
| `TARGET_REPOSITORY_ROOT` | Required | Required | Required |
| `EXPECTED_BRANCH`, `EXPECTED_HEAD` | Optional assertions; discover current values | Optional assertions; compare with audit | Optional assertions; compare with verification |
| `DOCUMENTATION_OBJECTIVE` | Optional, recommended | From accepted audit/owner; required context | Accepted handoff context |
| `APPROVED_DOCUMENTATION_PROFILE` | Optional preference only; audit recommends | Required, Gate 1 approved | Accepted handoff context |
| `APPROVED_DOCUMENTATION_SCOPE` | Not yet approved; audit proposes it | Required, exact Gate 1 approved scope | Accepted context; cannot expand commit inventory |
| `AUDIT_REPORT` | Output in conversation | Required accepted audit and handoff | Required accepted audit reference |
| `VERIFICATION_REPORT` | Not applicable | Output | Required accepted verification report |
| `OWNER_AUTHORIZATION` | Required read-only audit authorization | Required Gate 1 scope/generation authorization | Required Gate 2 acceptance and Gate 3 local commit authorization |
| `APPROVED_FILE_INVENTORY` | Not applicable | Defined by Gate 1 scope | Required exact Gate 2 accepted paths |
| `APPROVED_COMMIT_MESSAGE` | Not applicable | Not applicable | Required exact message or approved convention |

Other context such as intended audience, portfolio objectives, confidentiality restrictions, operational priorities, or known concerns may be supplied when applicable. A discovered value is not an owner approval. Missing required input, unavailable standards, or ambiguous repository paths is a stopping condition.

## Prompt 01 — Read-only repository audit

Use [01-repository-audit.md](01-repository-audit.md) to inventory and assess a target without modifying it. It returns an audit report and a proposed profile, document/diagram inventory, and verification plan. It creates no files and stops for Gate 1 owner approval.

```text
Use the toolkit prompt at {TOOLKIT_ROOT}/prompts/01-repository-audit.md.
TARGET_REPOSITORY_NAME: {repository identifier}
TOOLKIT_ROOT: {absolute path to toolkit checkout}
TARGET_REPOSITORY_ROOT: {absolute path to target checkout}
OWNER_AUTHORIZATION: I authorize a read-only audit of this target repository.
DOCUMENTATION_OBJECTIVE: {objective, or “not specified”}
EXPECTED_BRANCH: {optional branch assertion}
EXPECTED_HEAD: {optional commit or “no commits” assertion}
Optional audience, operational priorities, known concerns, and confidentiality limits: {values or “none supplied”}
Return the audit report and handoff in this conversation. Do not write files.
```

Review the proposed scope. Only explicit owner Gate 1 approval of the exact profile, documents, diagrams, and verification scope permits Prompt 02.

## Prompt 02 — Documentation generation and verification

Use [02-documentation-generation.md](02-documentation-generation.md) only after reviewing the audit and approving Gate 1. In a new session, paste or provide the complete audit report and handoff plus the owner's exact approval. It creates only approved target documentation, reports verification, and stops for Gate 2 acceptance and explicit Gate 3 local commit authorization.

```text
Use the toolkit prompt at {TOOLKIT_ROOT}/prompts/02-documentation-generation.md.
TARGET_REPOSITORY_NAME: {repository identifier}
TOOLKIT_ROOT: {absolute path to toolkit checkout}
TARGET_REPOSITORY_ROOT: {absolute path to target checkout}
AUDIT_REPORT: {complete accepted Prompt 01 report and handoff}
OWNER_AUTHORIZATION: {owner's explicit Gate 1 decision, exact profile, scope, files, diagrams, and verification scope}
DOCUMENTATION_OBJECTIVE: {accepted objective}
APPROVED_DOCUMENTATION_PROFILE: {accepted Profile 1, 2, or 3}
APPROVED_DOCUMENTATION_SCOPE: {exact approved document/diagram inventory, exclusions, and verification scope}
EXPECTED_BRANCH: {optional branch assertion}
EXPECTED_HEAD: {optional commit or “no commits” assertion}
Confidentiality and operational restrictions: {accepted constraints}
Generate and verify only this approved scope. Return the report and handoff; do not stage or commit.
```

Review the report against the standards and owner checklist. If accepted, record Gate 2 and separately authorize Gate 3, or make one explicit decision that clearly grants both.

## Prompt 03 — Documentation-only local commit

Use [03-documentation-commit.md](03-documentation-commit.md) only after Gate 2 acceptance and explicit local commit permission. In a new session, provide the audit and verification handoffs, exact accepted file paths, and approved commit message. The prompt verifies the baseline and index, stages only those paths, creates one local commit, and reports the result. It stops without remote publication.

```text
Use the toolkit prompt at {TOOLKIT_ROOT}/prompts/03-documentation-commit.md.
TARGET_REPOSITORY_NAME: {repository identifier}
TOOLKIT_ROOT: {absolute path to toolkit checkout}
TARGET_REPOSITORY_ROOT: {absolute path to target checkout}
AUDIT_REPORT: {accepted audit report/handoff}
VERIFICATION_REPORT: {accepted Prompt 02 report/handoff}
OWNER_AUTHORIZATION: Gate 2 documentation acceptance AND Gate 3 local commit authorization for the listed paths
APPROVED_DOCUMENTATION_PROFILE: {accepted profile}
APPROVED_DOCUMENTATION_SCOPE: {accepted scope}
APPROVED_FILE_INVENTORY: {exact accepted documentation paths}
APPROVED_COMMIT_MESSAGE: {exact commit message or approved convention}
EXPECTED_BRANCH: {optional branch assertion}
EXPECTED_HEAD: {optional commit assertion}
Do not push, publish, merge, tag, or deploy.
```

Any unrelated staged content, baseline drift, changed accepted file, failed verification, or missing authorization is a stop condition. Do not ask a prompt to clean up owner changes automatically.

## Standards and handoffs

The prompts require these accepted references: `AGENTS.md`, `README.md`, `docs/project-roadmap.md`, `docs/runbook.md`, `docs/toolchain.md`, `docs/lessons-learned.md`, and the [documentation](../standards/documentation-standard.md), [UML diagram](../standards/uml-diagram-standard.md), [verification](../standards/verification-standard.md), and [owner acceptance](../standards/owner-acceptance-checklist.md) standards.

Prompt 01 supplies the repository identity/root, toolkit reference identity, branch and HEAD, working-tree baseline, proposed profile and inventories, verification plan, risks, limitations, and Gate 1 decision request. Prompt 02 requires that accepted handoff and returns actual outputs, separate verification results, final baseline, limitations, and Gate 2/Gate 3 decisions. Prompt 03 requires those records and returns the commit ID, exact committed inventory, and final Git state. Handoffs may be provided in conversation or an owner-approved local file; do not create extra repository files solely for workflow state.

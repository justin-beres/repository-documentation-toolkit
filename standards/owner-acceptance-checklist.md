# Owner acceptance checklist

## Purpose and authority

Use these checklists to record owner decisions at audit/scope, documentation acceptance, and optional local commit gates. They are reusable prompts for review, not automated approval and not independent authorization. Applicable owner authorization and repository instructions take precedence, followed by toolkit governance and the documentation/UML and verification standards. Prompts cannot grant authority. Conflicts require clarification.

**Audience:** repository owners and delegates who review a repository audit, approve documentation scope, accept documentation, or authorize a local commit.

**Normative terms:** **MUST / MUST NOT** are mandatory; **SHOULD / SHOULD NOT** are recommended and require a recorded reason when omitted; **MAY** is optional. Checking a box records a decision or review action and never expands the scope of authorization stated in the gate.

The owner may mark a gate approved, rejected, or deferred and record conditions. Blocking findings must be reviewed before acceptance. A nonblocking limitation may be accepted explicitly with its impact recorded. Acceptance of documentation and authorization for a local commit may be given together only when the owner clearly authorizes both. Remote publication always has a separate gate.

## Gate 1 — Audit and scope approval

Complete before documentation is generated or existing target documentation is changed.

- [ ] Repository identity and explicit local root are correct.
- [ ] Branch, HEAD/no-commit state, tracked changes, untracked files, and staged index have been reviewed.
- [ ] Existing documentation inventory and useful content to preserve are identified.
- [ ] Git tracking eligibility and applicable ignore restrictions were checked for every proposed documentation path; owner decisions are recorded before approval.
- [ ] Implemented functionality and its evidence have been summarized; planned, partial, inferred, and unknown behavior are distinguished.
- [ ] Architecture assessment is evidence-based and does not assume a particular style.
- [ ] Documentation gaps, contradictions, risks, and limitations are identified.
- [ ] Documentation Profile 1, 2, or 3 is proposed with rationale based on function, architecture, components/integrations, deployment, risk, audiences, maintenance, and portfolio objectives.
- [ ] Proposed document inventory, locations, audiences, and purpose are listed.
- [ ] Proposed diagrams are listed with the question, audience, category, and evidence basis for each; unneeded categories are excluded.
- [ ] Confidentiality and security considerations are addressed without exposing sensitive values.
- [ ] Verification scope and any test/runtime actions are stated, including safety and authorization limits.
- [ ] Existing-file replacement, deletion, renaming, or substantial restructuring is explicitly identified for approval, if proposed.
- [ ] Exclusions and unresolved questions are recorded.
- [ ] **Owner explicitly authorizes the listed documentation generation and changes.**

**Gate 1 decision:** [ ] Approved  [ ] Rejected  [ ] Deferred

Conditions or requested changes:

> [Record conditions or requested changes.]

Owner and date:

> [Owner name and date.]

## Gate 2 — Documentation acceptance

Review the exact final file inventory and verification results. Resolve blocking findings before accepting.

- [ ] README accurately describes purpose, implemented capabilities, prerequisites, start/use guidance, architecture, documentation links, and known limitations as applicable.
- [ ] Operational runbook procedures match implementation; commands, prerequisites, side effects, and unverified steps are clear.
- [ ] Architecture documentation accurately represents boundaries, components, interfaces, dependency direction, runtime/data flows, persistence, integrations, deployment, security considerations, and limitations where applicable.
- [ ] Developer guide is useful for the repository's actual development workflow and does not prescribe unsupported conventions.
- [ ] Repository audit record identifies date, repository/revision/state, scope, methodology, evidence, findings, gaps, risks, limitations, and owner decisions.
- [ ] AGENTS.md instructions are accurate, durable, nonconflicting, and preserve existing valid instructions.
- [ ] Diagrams answer approved questions; notation, boundaries, relationships, status, and evidence are semantically correct.
- [ ] Diagram sources and rendered outputs agree; syntax, rendering, SVG integrity, links, and visual readability results are reported separately.
- [ ] If owner-assisted visual review is used, the owner explicitly accepts each actual SVG by path and SHA-256; local hashes match. PNG-proxy review is recorded separately.
- [ ] Markdown links, source references, headings, terminology, trailing whitespace, and EOF blank lines have been checked across tracked, untracked, and explicitly approved ignored outputs.
- [ ] Verification evidence supports material claims; NOT RUN, BLOCKED, and NOT APPLICABLE items are not represented as PASS.
- [ ] Confidentiality review covers approved documentation, diagrams, diagnostic excerpts, and states pattern-scan limitations.
- [ ] Historical audit findings remain intact; later resolutions are recorded separately with status and evidence.
- [ ] Known limitations, outstanding technical risks, and unresolved owner decisions are visible.
- [ ] Pre-existing owner changes and untracked files are preserved; only approved paths changed.
- [ ] Final documentation inventory matches the approved scope; any scope changes received approval.
- [ ] All blocking findings have been resolved or returned for decision.
- [ ] Any accepted nonblocking limitations and their impact are recorded below.
- [ ] **Owner accepts the listed documentation deliverables** (select only for a final Accepted Gate 2 decision).

**Gate 2 decision:** [ ] Accepted  [ ] Conditional mechanical-correction authorization only  [ ] Rejected  [ ] Deferred

Conditional authorization is not final documentation acceptance or commit authorization. If selected, complete the fields below. After the authorized corrections and successful re-verification, return the updated report and hashes for a renewed Gate 2 decision.

Approved paths and original report/hash reference:

> [List exact paths and the accepted report/manifest.]

Allowed mechanical corrections only:

> [Specify exact formatting-only operations.]

Conditions that must pass:

> [Specify unchanged-content, hash, and verification conditions.]

Owner and date:

> [Owner name and date.]

Conditional authorization does not permit substantive content or diagram changes, inventory expansion, or staging/commit.

Accepted limitations and rationale:

> [Record accepted limitations and rationale.]

Outstanding risks or conditions:

> [Record outstanding risks or conditions.]

Owner and date:

> [Owner name and date.]

## Gate 3 — Local commit authorization

Use only after Gate 2 acceptance. This gate authorizes a local commit only when explicitly approved.

- [ ] Accepted documentation file inventory is listed exactly.
- [ ] Current branch, index, and worktree have been inspected; unrelated owner changes are identified and protected.
- [ ] Only the accepted paths are staged explicitly; no unrelated files are included.
- [ ] Staged name/status and complete staged diff have been reviewed.
- [ ] Staged whitespace, links/references, and confidentiality have been checked.
- [ ] Commit message or approved message convention is identified.
- [ ] Post-commit checks will record commit identifier, committed file inventory, and final Git status.
- [ ] **Owner explicitly authorizes the local commit of these staged documentation files.**

**Gate 3 decision:** [ ] Authorized  [ ] Not authorized  [ ] Deferred

Approved paths:

> [List approved documentation paths.]

Commit message/convention:

> [Record commit message or approved convention.]

Owner and date:

> [Owner name and date.]

Gate 2 and Gate 3 may be approved in one owner decision only if that decision clearly states both documentation acceptance and local commit authorization. No checklist status or approval authorizes staging before the approved inventory and staged content are inspected.

## Separate remote publication authorization

Push, pull request creation, merge, tag creation, release publication, public visibility change, and deployment each require separate explicit owner authorization identifying the action and scope. Gate 2 or Gate 3 does not grant any of these permissions.

## Acceptance record template

Copy and complete this record as appropriate. Its storage location is determined by the owner; it does not have to be committed to every target repository.

```text
Repository name:
Repository root or reference:
Branch:
Baseline commit (or no commits):
Documentation profile and rationale:
Approved deliverables:
Verification summary and report reference:
Accepted limitations:
Outstanding risks:
Owner decisions / conditions:
Gate 1 decision and date:
Gate 2 decision and date:
Gate 3 local commit authorization and date (if applicable):
Separately authorized remote/publication action (if any):
Authorized next action:
```

## Related standards

- [Documentation standard](documentation-standard.md) defines scope, evidence, profiles, content, confidentiality, and maintenance.
- [UML diagram standard](uml-diagram-standard.md) defines diagram selection, semantics, sources, rendering, and readability.
- [Verification standard](verification-standard.md) defines checks, outcomes, integrity, and reports.

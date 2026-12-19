# Master Prompt 03 — Documentation-only local commit

## Purpose

Create and verify one local Git commit containing only the exact, owner-accepted documentation inventory. This prompt does not authorize any remote or publication action.

## Inputs

| Parameter | Requirement | Use |
| --- | --- | --- |
| `TOOLKIT_ROOT` | **Required, human-supplied.** | Absolute read-only toolkit root. |
| `TARGET_REPOSITORY_ROOT` | **Required, human-supplied.** | Absolute target repository root. |
| `EXPECTED_BRANCH`, `EXPECTED_HEAD` | Optional assertions; recommended. | Expected target branch and HEAD/no-commits state. Stop if current state differs. |
| `DOCUMENTATION_OBJECTIVE`, `APPROVED_DOCUMENTATION_PROFILE`, `APPROVED_DOCUMENTATION_SCOPE` | Required as handoff context. | Accepted purpose, profile, and scope; use to check consistency, not expand the file list. |
| `AUDIT_REPORT` | Required handoff. | Audit report identifying baseline, scope, and owner Gate 1 decision. |
| `VERIFICATION_REPORT` | **Required, accepted handoff.** | Prompt 02 report, final baseline, verification evidence, limitations, and accepted-content SHA-256 manifest or an adequate documented alternative. |
| `OWNER_AUTHORIZATION` | **Required, human-supplied.** | Explicit Gate 2 documentation acceptance and explicit Gate 3 local commit authorization. One authorization may cover both only if it clearly states both. |
| `APPROVED_FILE_INVENTORY` | **Required, exact paths.** | Complete list of accepted documentation files authorized for this commit. |
| `APPROVED_COMMIT_MESSAGE` | **Required.** | Exact owner-approved commit message or explicitly approved message convention. |

These are human-supplied workflow labels, not executable configuration variables. If either report, decision, inventory, or authorization is unavailable, ambiguous, or conditional in a way that remains unmet, stop and request it.

## Required toolkit references

Read and confirm access to `AGENTS.md`, `README.md`, `docs/project-roadmap.md`, `docs/runbook.md`, `docs/toolchain.md`, `docs/lessons-learned.md`, and all four standards in `standards/` before acting. If a reference is unavailable or a conflict exists, stop. Standards govern requirements; this prompt operationalizes only the local commit workflow.

## Authority and boundaries

- `TOOLKIT_ROOT` is read-only. Do not modify toolkit content or store target documentation there.
- Verify the roots are explicit, separate, non-overlapping, and that `TARGET_REPOSITORY_ROOT` is the intended repository. Do not access unrelated repositories.
- Documentation acceptance alone does not authorize a commit. Require explicit local commit permission. This prompt never authorizes push, pull request, merge, tag, release, visibility change, or deployment.
- Work only on `APPROVED_FILE_INVENTORY`. Do not edit file content during this prompt. If accepted content has changed since review, stop for renewed documentation verification and acceptance.
- Do not install tools, change environment configuration, rewrite history, amend commits, switch branches, merge, or change Git configuration.
- Do not automatically unstage, revert, stash, reset, delete, or overwrite owner work. Stop and request owner direction when a conflict or unexpected state is found.
- Do not expose secrets in output. A suspected credential requires a safe report and stop; it does not authorize rotation, deletion, or history rewriting.

## Preflight checks

Before staging anything:

1. Confirm explicit Gate 2 acceptance and Gate 3 local commit authorization, exact approved paths, and approved message. If approval is combined, verify it clearly authorizes both acceptance and commit.
2. Read `AUDIT_REPORT` and `VERIFICATION_REPORT`. Confirm report target identity, approved scope, final verified inventory, accepted limitations, and no unresolved blocking findings.
3. Record toolkit root/version or Git commit (or no-commit state) and standards read. Verify target identity, root, branch, HEAD/no-commits, remotes if relevant, working-tree status, staged index, and current approved-file content.
4. Compare current target state to the final Prompt 02 baseline: branch, HEAD, tracked changes, untracked files, staged files, approved documentation paths, and relevant source files. Check protected hashes when reported.
5. Stop if branch/HEAD changed, accepted files changed, new material changes affect accuracy, verification is stale, owner files changed unexpectedly, or baseline drift affects the accepted scope. Request a refreshed audit/verification or owner decision. Do not automatically revert, stash, reset, or overwrite.
6. Verify every approved path exists and is a documentation deliverable included in Gate 2. Check for path traversal or paths outside the target root. Ensure no approved inventory path resolves into the toolkit.
7. Compare each approved file's current SHA-256 to the Prompt 02 accepted-content manifest. If a hash differs, or is missing and no sufficient alternative content-identity evidence exists, stop for renewed documentation review and acceptance. Do not presume an edit is immaterial.
8. Inspect the index before staging. If any unrelated staged path exists, stop and report exact paths; do not unstage them. An empty index or an index containing only an approved subset is eligible to proceed. Preserve matching approved staged entries. If an explicitly authorized mechanical correction has a renewed Gate 2 acceptance and revised Prompt 02 manifest, an older staged version of that approved path may be explicitly re-staged under the procedure below.
9. Confirm no blocking verification failure remains unresolved. An accepted nonblocking limitation is permissible only when owner disposition is recorded.

## Explicit staging

Stage only the individual, exact paths in `APPROVED_FILE_INVENTORY`. With an empty index, stage each approved path. With an existing index containing only approved paths, preserve entries that match the accepted report and stage only missing approved paths. For a corrected approved path, use an explicit path-specific add to update that entry only after the revised Prompt 02 report and renewed Gate 2 acceptance establish its new approved hash. Preserve all other approved staged entries and repeat the complete staged-content verification. Do not use blanket or broad path staging such as `git add .`, `git add -A`, `git add --all`, or `git commit -a`. Do not stage source, tests, dependencies, configuration, credentials, operational data, or unrelated owner files.

If a command would include files beyond the explicit inventory, do not use it. If staging scope cannot be kept exact or a pre-existing index conflict exists, stop without attempting cleanup.

## Staged-content verification

Before commit, independently verify and report:

- Staged paths and change types exactly match `APPROVED_FILE_INVENTORY`.
- Staged count and names match owner approval; no unexpected staged files exist.
- Full staged content matches the accepted Prompt 02 content and contains no unapproved edits.
- `git diff --cached --check` passes; direct whitespace/EOF checks also cover approved text outputs not represented in the index.
- Relative references are valid.
- Staged documentation and diagrams have been checked for sensitive values; do not reproduce a suspected secret.
- Unrelated owner changes and protected files remain intact.
- The approved commit message/convention is satisfied.

Use the verification standard's PASS/FAIL/NOT RUN/BLOCKED/NOT APPLICABLE labels. If any check fails, do not commit. Report exact state and request owner guidance. Do not automatically unstage or alter the index.

## Local commit and post-commit verification

Only after all checks pass and explicit authorization is confirmed, create exactly one local commit using `APPROVED_COMMIT_MESSAGE` or the approved convention. Do not amend, rewrite history, create another commit, switch branches, merge, tag, or perform a remote operation.

If commit creation fails, report the failure and inspect/report the resulting branch, HEAD, index, and working tree without attempting cleanup unless explicitly authorized.

After a successful commit, verify and record:

- New commit identifier and message.
- Parent commit or root-commit status.
- Current branch.
- Committed file inventory and change types; confirm exact approved documentation paths only.
- Final staged index and working-tree state.
- Preservation of pre-existing unrelated modifications and untracked files.
- Protected-file hashes when applicable.
- No remote or publication operation occurred.

Do not require a globally clean working tree if unrelated owner work existed beforehand.

## Completion report and handoff

Report executive summary; owner authorization; pre-commit baseline; accepted file inventory; staged inventory and content review; whitespace/reference/confidentiality results; commit ID/message; commit inventory; preservation results; final branch/HEAD/index/working-tree status; limitations; and recommended next action.

```text
Target repository name and identity:
TARGET_REPOSITORY_ROOT:
Toolkit root and reference version/commit (or no commit), standards read:
Pre-commit branch and HEAD:
Accepted audit and verification report references:
Gate 2 acceptance and Gate 3 authorization (owner/date/scope):
APPROVED_FILE_INVENTORY:
APPROVED_COMMIT_MESSAGE:
Staged verification results:
Commit identifier and parent/root status:
Committed file inventory:
Final working-tree baseline (tracked/untracked/staged):
Known limitations and outstanding risks:
Authorized next action: STOP; no remote operation authorized
```

## Acceptance criteria

The commit workflow is complete only when explicit Gate 2 acceptance and Gate 3 local commit authorization are recorded, the staged inventory and content exactly match the approved documentation paths, all required staged checks pass, exactly one local commit is created with the approved message, the committed inventory is verified, and the final branch/HEAD/index/working tree and preservation results are reported. If any preflight or staged check fails, do not commit; report the blocker and stop without cleaning up owner state.

## Stop condition

Stop after reporting the verified local commit, or after reporting a blocked/failed preflight without attempting cleanup. Never push, create a pull request, merge, tag, release, change visibility, or deploy. Each remote action requires separate explicit owner authorization and a separately scoped workflow.

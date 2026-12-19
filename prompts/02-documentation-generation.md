# Master Prompt 02 — Documentation generation and verification

## Purpose

Create and verify only the owner-approved documentation deliverables for a target repository. Apply the toolkit standards, preserve existing owner work, and return a documented verification report for owner review.

This prompt is repository-independent. It does not authorize technical remediation, Git staging/commit, or remote publication.

## Inputs

Supply each applicable value. Missing required input, ambiguous authorization, inaccessible standards, or unresolved scope conflict is a stop condition.

| Parameter | Requirement | Use |
| --- | --- | --- |
| `TOOLKIT_ROOT` | **Required, human-supplied.** | Absolute path to the accepted toolkit reference. |
| `TARGET_REPOSITORY_ROOT` | **Required, human-supplied.** | Absolute path to the target repository. |
| `EXPECTED_BRANCH`, `EXPECTED_HEAD` | Optional assertions; strongly recommended. | Expected branch and commit/no-commits state. Discover actual state and stop on mismatch. |
| `DOCUMENTATION_OBJECTIVE` | Required from accepted audit or owner input. | Purpose and audience to preserve during generation. |
| `APPROVED_DOCUMENTATION_PROFILE` | **Required, Gate 1 approved.** | Profile 1, 2, or 3. |
| `APPROVED_DOCUMENTATION_SCOPE` | **Required, Gate 1 approved.** | Exact deliverables, locations, diagram inventory, exclusions, and verification scope. |
| `AUDIT_REPORT` | **Required, accepted handoff.** | Complete Prompt 01 report and handoff record, supplied in-session or by an owner-approved local reference. |
| `OWNER_AUTHORIZATION` | **Required, human-supplied.** | Explicit Gate 1 approval for the exact documentation generation/change scope and verification activities. |
| `CONDITIONAL_CORRECTION_AUTHORIZATION` | Required only for a post-Gate-2 mechanical correction. | Owner authorization naming exact paths, formatting-only operations, conditions, and initial accepted report/hash manifest. It does not grant final acceptance, inventory expansion, or commit permission. |
| `VERIFICATION_REPORT` | Not an input. | Produced by this prompt for Prompt 03. |
| `APPROVED_FILE_INVENTORY`, `APPROVED_COMMIT_MESSAGE` | Not a commit authorization here. | Prompt 03 inputs after owner acceptance. |

These are human-supplied workflow labels, not executable configuration variables. Supply audience, confidentiality limits, and operational constraints from the audit/owner when applicable.

## Required toolkit references

Read and confirm access to `AGENTS.md`, `README.md`, `docs/project-roadmap.md`, `docs/runbook.md`, `docs/toolchain.md`, `docs/lessons-learned.md`, and all four standards: `standards/documentation-standard.md`, `standards/uml-diagram-standard.md`, `standards/verification-standard.md`, and `standards/owner-acceptance-checklist.md`.

If any required reference is unavailable or conflicts with the accepted scope, stop and report the issue. Do not substitute generic practices or silently modify an accepted standard. The standards govern requirements; this prompt applies them to the approved scope.

## Authority and boundaries

- The toolkit is a read-only reference. Do not modify `TOOLKIT_ROOT` or store target-specific documentation there.
- Confirm explicit, distinct, non-overlapping roots. All approved target outputs must remain inside `TARGET_REPOSITORY_ROOT` and within `APPROVED_DOCUMENTATION_SCOPE`.
- Do not access unrelated repositories or follow links outside the target root without owner approval.
- Gate 1 approval authorizes only the listed documentation changes and verification. It does not authorize technical remediation, source/test/dependency/configuration changes, software installation, persistent environment changes, production access, or Git operations.
- Preserve all pre-existing owner modifications, untracked files, and staged content. Do not overwrite, remove, move, revert, stash, reset, or unstage owner work. If a proposed output path already contains owner material not covered by explicit approval, stop for direction.
- Do not expose credentials, tokens, private keys, personal, financial, clinical, customer, or proprietary operational details in docs, diagrams, reports, or examples. Describe sensitive risks without reproducing values.
- A suspected secret does not authorize rotation, deletion, history rewriting, or remediation. Avoid copying the value, pause affected work, and report the risk safely.
- Do not stage, commit, push, open a pull request, merge, tag, publish, or deploy.

## Preconditions and session-independent preflight

1. Confirm the owner supplied explicit Gate 1 approval of `APPROVED_DOCUMENTATION_PROFILE`, exact files/locations, diagrams, and verification scope. A proposed audit scope is not approval.
2. Read the complete audit report, evidence, baseline, limitations, and owner decisions. If the audit report or approval is incomplete, unavailable, or ambiguous, stop and request it.
3. Confirm toolkit standards are accessible and record toolkit root, Git HEAD/commit or no-commit state, and reference identity. When no commit is available, record the standards files read and their SHA-256 hashes when practical; do not treat hashes as authorization.
4. Verify target identity and both canonical roots; ensure roots are separate and non-overlapping.
5. Discover root and path-scoped target instructions (`AGENTS.md` and equivalent) relevant to approved files. Resolve them against toolkit requirements and owner authorization; stop on conflict.
6. Record current branch, HEAD/no-commits, working-tree status (tracked/untracked), staged index, and relevant repository identity. Compare supplied `EXPECTED_BRANCH`/`EXPECTED_HEAD` and Prompt 01 baseline.
7. Compare current inventory and status with the audit handoff: branch, HEAD, existing tracked changes, untracked files, staged files, approved documentation files, and source/configuration files material to claims. Identify owner changes and hashes for protected files where useful.
8. If material drift could invalidate evidence, profile, approval, safety assessment, or output ownership, stop and report it. Do not automatically revert, stash, reset, or overwrite. Request a refreshed audit or explicit owner decision.
9. Reconfirm exact approved path inventory and exclusions. Do not expand scope based on convenience or a newly discovered gap; report it for owner approval.
10. Confirm the audit's tracking-eligibility results still apply. If an approved output path is now ignored or its tracking status is unresolved, stop and request owner guidance; do not change `.gitignore` or force-add it. Preserve the scoped ignored-document metadata baseline and do not inspect unrelated ignored files.

## Generate approved documentation

Produce only the approved documents and diagram sources/outputs. Apply the documentation standard for purpose, audience, evidence classes, repository profile, document-specific content, existing-document preservation, historical audit findings, confidentiality, and maintenance.

Depending on the approved inventory, this may include README, AGENTS, architecture documentation, runbook, developer guide, repository audit record, or other specified documents. The profile does not automatically require every document or diagram.

- Preserve accurate and useful existing content. Link to it where appropriate. Replacing, deleting, renaming, or materially restructuring existing docs requires explicit approval.
- Cite material implementation claims to target paths/symbols, configuration, dependency declarations, tests, or observed results. Keep static inspection distinct from verified execution. Use Implemented, Partially implemented, Planned, Inferred, and Unknown classifications consistently.
- Do not invent design rationale, capabilities, architecture, deployment, operational procedures, security properties, or test results. Label uncertainty and identify contradictory evidence.
- Keep the original audit record historically accurate. Add a distinct post-audit resolution section for resolved, partially resolved, outstanding, deferred, not applicable, or owner-decision findings, with evidence and date.
- Keep all outputs inside the target root and approved paths. If an existing path is modified, inspect its current content and confirm that change was authorized and owner work is preserved.

## Develop approved diagrams

Create only diagrams in the approved diagram inventory, using categories and notation governed by the UML diagram standard. For each, retain purpose, audience, scope, abstraction, evidence, exclusions, and distinction between static dependency, runtime interaction, data flow, and deployment. Do not conceal architectural deviations or imply unsupported deployment.

Use descriptive, lowercase, hyphen-separated filenames. Keep editable `.puml` source with `.svg` output unless a different source format was explicitly justified and approved. Use valid relative links and consistent terminology. Do not use remote includes, themes, or assets by default. Do not overwrite existing diagram sources or outputs without explicit approval.

## Local rendering preflight

Rendering is conditional on approved diagram scope and available, authorized prerequisites. Before rendering:

1. Identify the active shell and version, Java and version, approved PlantUML executable/JAR and version, and JAR provenance/checksum when an approved checksum is available.
2. Identify available Graphviz executables and versions. Determine which executable PlantUML actually uses, using PlantUML's diagnostic/test mechanism. The shell-resolved `dot` may differ.
3. Test Java/PlantUML/Graphviz integration. Refer to `docs/toolchain.md` and the UML standard: the prior baseline's PlantUML `-testdot` reported Graphviz 2.44.1 while shell `dot` reported 13.1.2.
4. If needed and permitted by existing tools, explicitly select the intended Graphviz executable using a documented PlantUML/Graphviz mechanism and process-scoped configuration. Do not guess environment variable names, alter persistent environment variables, or change PATH. Verify the selected executable through PlantUML's diagnostic output.
5. Inspect sources for remote includes/assets; render locally only. If a prerequisite is unavailable, do not download/install it. Mark the checks BLOCKED and ask the owner before any configuration or tool change outside the approved scope.

## Controlled diagram validation and rendering

Use an isolated, uniquely named temporary directory outside existing approved output paths. Verify the installed PlantUML command-line options before use. For the approved sources:

1. Run syntax validation and capture command, version, exit code, and diagnostics.
2. Render locally to the isolated temporary directory; check process exit code.
3. Inventory expected output names/counts; verify each expected SVG exists and is nonempty.
4. Parse SVG as XML using an already available local parser or inspect it with an approved local tool. Check SVG root/structure, renderer error markers/content, and external references.
5. Inspect source and SVG text for sensitive values without copying any discovered secret into the report.
6. Compare outputs with the approved diagram inventory and source names. Copy only verified outputs to approved target paths after confirming each destination is new or explicitly approved for replacement.
7. Preserve unrelated outputs. Remove only temporary artifacts this workflow itself created, after verifying the temporary directory is within the chosen disposable location. Do not delete pre-existing files.
8. Open each final SVG in an SVG-compatible viewer and inspect legibility, crop, overlap, layout, labels, grouping, contrast, and consistency. Record semantic review, syntax, rendering, SVG integrity, and visual review separately.

If a viewer or validation tool is unavailable, report NOT RUN or BLOCKED; do not claim visual or structural acceptance. A render passing does not prove diagram semantics.

If direct visual inspection of a final SVG is unavailable, the owner MAY inspect the actual SVG and provide explicit visual acceptance naming each file and its SHA-256. Recompute each local SVG hash before recording owner-assisted visual PASS. Keep this result distinct from automated SVG structure checks and any PNG-proxy visual review; a PNG proxy does not establish visual acceptance of the SVG. Without matching owner confirmation, report visual review as NOT RUN or BLOCKED.

## Documentation and safe regression verification

Apply all relevant verification categories in the verification standard: baseline/scope; functional and architectural accuracy; diagram semantics, syntax, rendering, integrity, and visual readability; Markdown and references; operational guidance; regression checks if safe and authorized; confidentiality; and working-tree integrity.

Directly inspect every approved text output for trailing spaces/tabs and unnecessary blank lines at EOF, including tracked, untracked, and specifically approved ignored files. Preserve one normal terminating newline, intentional Markdown hard-break whitespace, and meaningful fenced-code content. Review context before correction; do not strip whitespace blindly. Also verify relative links and referenced files, source evidence, headings, code fences, terminology, status classifications, internal consistency, and diagram source/render pairs. Do not rely only on `git diff --check`.

When verification finds a documentation or diagram defect within the approved scope, correct it and rerun every affected check. If a correction would add a deliverable, alter unrelated owner content, or exceed approved scope, report the issue and request owner approval instead. Never change software implementation to make documentation pass.

After Gate 2, make a mechanical formatting correction only when the owner explicitly authorizes conditional correction of the exact paths and operations. Record original hashes first; change no substantive text or diagram semantics. Recheck substantive content/rendering semantics, recompute hashes for corrected files, confirm unaffected hashes are unchanged, and repeat all affected and required verification. Return the revised manifest and report for renewed owner Gate 2 acceptance. Conditional authorization is not automatic acceptance or Gate 3 commit permission. Stop if content changes substantively or any check fails.

Run application commands or tests only when explicitly included in the approved verification scope and safe. Before execution assess production access, external APIs, database/filesystem writes, sensitive data, credentials, network, installation, and resource effects. Prefer existing isolated environments. Do not install dependencies or launch a production-connected application without separate authorization. Do not change application code or tests to fix failures. Report tests not performed as NOT RUN, BLOCKED, or NOT APPLICABLE with reasons.

## Final integrity review

Before reporting:

- Compare initial and final target inventories, status, index, and protected hashes where applicable.
- Preserve metadata and hashes for approved ignored documentation; inspect no unrelated ignored files. Report tracking eligibility and any unresolved restriction.
- Confirm only approved target documentation paths were created or changed.
- Confirm the staged index matches its initial baseline; this prompt staged no files and altered no pre-existing staged content. Confirm no toolkit files were modified.
- Confirm application source, tests, dependency manifests, operational configuration, and operational data remain unchanged.
- Review documentation, diagram source, SVG, diagnostics included in scope, and final file list for sensitive disclosure. Report scan limits; a pattern scan is not proof that all sensitive content is absent.
- Report all files created/modified and all unexpected or blocked changes. If unexpected changes appear, stop and request owner direction; do not restore them automatically.

## Required verification report and handoff

Provide a completion report with: executive summary; scope and exclusions; initial target baseline; outputs created/modified; diagram inventory; tool provenance and versions; separate semantic, syntax, render, SVG, visual (method identified), Markdown/link, functional/architectural, operational/regression, confidentiality, and integrity results; each result labeled PASS, FAIL, NOT RUN, BLOCKED, or NOT APPLICABLE; evidence; failures; limitations; post-audit resolution statuses; final approved file inventory; a SHA-256 manifest for every approved output; and final target Git status. For owner-assisted SVG visual review, report the owner's explicit confirmation and matching file hashes; keep PNG-proxy results separate. Use an available local hashing tool without installation or environment change. If hashes cannot be produced, state the limitation and include another owner-reviewable way to establish accepted content identity.

End with this session-independent handoff. Do not create an extra file unless its storage is explicitly owner-approved.

```text
Target repository name and identity:
TARGET_REPOSITORY_ROOT:
Toolkit root and reference version/commit (or no commit), standards read:
Generation/verification date:
Target branch:
Target HEAD (or no commits):
Initial and final working-tree baseline (tracked/untracked/staged):
Approved documentation profile:
Approved scope and actual documentation inventory:
SHA-256 manifest for each final approved file (or documented limitation):
Approved diagram inventory and source/render paths:
Verification results by category (PASS/FAIL/NOT RUN/BLOCKED/NOT APPLICABLE):
SVG visual review method and owner confirmations/hash matches (if applicable):
Tool versions/provenance and Graphviz executable PlantUML used (or limitation):
Known limitations and outstanding risks:
Owner Gate 2 documentation acceptance (decision, scope, date; or pending):
Owner Gate 3 local commit authorization (separately explicit, or pending):
Authorized next action: STOP; owner review before Prompt 03
```

## Acceptance criteria

Generation is complete only when exactly the approved documentation scope has been produced; claims, diagrams, and procedures have the evidence and classifications required by the standards; applicable verification categories have separate outcomes and evidence; limitations and failures are explicit; initial owner changes and index state are preserved; no unapproved file or toolkit file changed; and the report requests Gate 2 acceptance and, separately, Gate 3 commit authorization. NOT RUN or BLOCKED checks must not be represented as passed. Failed or incomplete checks may be reported, but do not constitute successful acceptance.

## Stop condition

Deliver the documentation and verification report. Stop for owner Gate 2 acceptance and explicit local commit authorization before Prompt 03. A successful report is not acceptance, and documentation acceptance alone is not commit authorization.

Do not perform technical remediation, modify unrelated application code/tests/dependencies/configuration, install software, access unauthorized systems, stage, commit, push, merge, tag, publish, or deploy.

# Verification standard

## 1. Purpose and scope

This standard defines evidence-based checks for repository audits and documentation work, including repository integrity, content, diagrams, operational guidance, confidentiality, and optional local commits. Checks are proportional to approved scope and repository risk. This standard does not authorize target-repository modification, unsafe software execution, installation, Git staging, commit, or remote publication.

## 2. Audience, terminology, and authority

The audience includes authors, reviewers, owners, and AI-assisted tools. **MUST / MUST NOT** are mandatory; **SHOULD / SHOULD NOT** are recommended, with documented justification for omission; **MAY** is optional. Applicable owner authorization and repository instructions take precedence, then toolkit governance, documentation/UML standards, this verification standard, and workflow prompts. A workflow prompt cannot grant authority. Conflicts require pausing and owner clarification.

Claim evidence classifications are defined in the [documentation standard](documentation-standard.md). Verification outcome labels are independent of those classifications:

| Result | Meaning |
| --- | --- |
| **PASS** | The defined check was performed, expected evidence was observed, and the stated pass criteria were met within the reported scope. |
| **FAIL** | The check was performed and a required criterion was not met. |
| **NOT RUN** | The check was not attempted. State why when relevant. |
| **BLOCKED** | The check could not be completed because of a dependency, permission, safety limit, or other obstacle. Identify the blocker. |
| **NOT APPLICABLE** | The check does not apply to this scope, with a brief reason. |

A check not performed MUST NOT be reported as PASS. Report nonblocking observations and limitations separately from result labels. Identify blocking findings that prevent acceptance and nonblocking findings that the owner may accept.

## 3. Verification framework

For each applicable category below, record the check performed, scope, result, supporting evidence, limitations, and failures. A category may contain multiple checks with separate results. A successful category result does not imply success in another category.

| Category and objective | Required checks | Evidence and PASS criteria | FAIL / reporting conditions |
| --- | --- | --- | --- |
| **1. Repository baseline** — establish the exact state and authorized boundary. | Record root, branch, HEAD or no commits, relevant remotes, tracked modifications, untracked files, staged files, documentation inventory, and approved edit scope. | Commands/output or inventory; initial state is recorded and any difference from the reported baseline is resolved with the owner before writes. | Missing or conflicting baseline, unexpected owner changes, or scope ambiguity: stop affected writes and report. |
| **2. Documentation scope** — ensure deliverables are proportional and approved. | Record selected profile, selection rationale, audiences, document/diagram inventory, exclusions, and approval. | Owner approval and inventory; every created/changed deliverable is within approved scope. | Unapproved scope expansion, unjustified profile, or omitted material owner decision. |
| **3. Functional accuracy** — check current behavior claims. | Compare claims with entry points, source, configuration, dependency manifests, tests, and traced workflows as applicable; distinguish static inspection from execution. | Exact paths/symbols, test/command result, or observation; claims are supported or explicitly labeled Partial, Planned, Inferred, or Unknown. | Contradictions presented as fact, unsupported commands/capabilities, or unreported uncertainty. |
| **4. Architectural accuracy** — check boundaries and relationships. | Inspect module/component structure, interfaces, imports/dependencies, composition, persistence, external integrations, and deployment evidence as applicable. | Source/configuration references or observations; documented architecture reflects implementation and identifies style only when evidenced. | Invented style/topology, reversed static dependency, concealed violation, or unsupported ownership/lifecycle relation. |
| **5. Diagram semantic verification** — check model meaning. | Review boundary, abstraction, notation, relationships, direction, multiplicity, behavior/status, and evidence against the UML standard. | Reviewed `.puml`/source and evidence map; every material element and relationship is justified and categories are labeled correctly. | Semantic misuse, material unsupported relation, or diagram/prose mismatch. Syntax success is not this check. |
| **6. Diagram syntax verification** — check source grammar. | Run the selected local diagram parser/PlantUML validation for each approved source; capture errors and version. | Command/result and tool version; all in-scope sources pass syntax validation. | Syntax errors, missing source, or validation not run represented as success. |
| **7. Diagram rendering verification** — check output production/integrity. | Render expected SVGs locally; inventory outputs; check presence, nonzero size, XML/SVG parse, error markers/content, and unexpected external resources. | Render output, file inventory, parser/inspection result; all expected outputs are valid and correspond to sources. | Missing, empty, malformed, error-diagram, mismatched, remotely dependent, or sensitive output. |
| **8. Diagram visual verification** — check reader usability. | Inspect the final SVG directly where possible; otherwise the owner may inspect that SVG and confirm its path and SHA-256. Record PNG-proxy review separately. Inspect text, cropping, overlap, layout, grouping, labels, contrast, size, and complexity. | Reviewer/method or explicit owner confirmation tied to matching SVG hashes; each in-scope diagram is readable and fits its stated question. | Legibility/layout failure; a proxy alone does not verify the SVG. Without direct or owner-assisted evidence, report NOT RUN or BLOCKED, never PASS. |
| **9. Markdown and references** — check document usability and navigation. | Check headings, code fences, relative links, referenced files/source paths, diagram links, whitespace, terminology, and internal consistency. Include untracked files. | Link-check results or manual inventory; all in-scope references resolve and formatting defects are absent or documented. | Broken/stale references, inconsistent claims, malformed structure, or omission of untracked content. `git diff --check` alone is insufficient because untracked files may not be covered. |
| **10. Operational procedures** — check whether instructions are safe and evidence-grounded. | Inspect prerequisites, commands, targets, permissions, side effects, configuration, data/network impact, recovery and environment assumptions; distinguish verified execution from inferred guidance. | Command review and authorized execution result if performed; steps are supported, scoped, and clearly label unverified procedures. | Unsafe/unapproved side effect, wrong target, secret exposure, invented step, or unverified command presented as verified. |
| **11. Regression verification** — protect behavior when execution is safe and relevant. | Decide whether tests/startup/execution are necessary and authorized; assess production access, external APIs, database writes, sensitive data, credentials, network and resource effects; prefer existing isolated environments. | Approved test scope, environment, commands, and observed results; tests were safe and authorized and results are accurately stated. | Unsafe/unapproved run, destructive side effect, or false claim of passing. If unsafe/not needed, report NOT RUN or NOT APPLICABLE with reason. |
| **12. Confidentiality** — prevent sensitive disclosure. | Inspect Markdown, diagram sources/renders, diagnostic excerpts, and staged content where applicable for sensitive values and detail. Consider pattern scans and manual context review. | Files/review method and results; no identified exposure in scope, with scan limits stated. | Sensitive content found or included; a pattern scan alone cannot establish complete absence. Report exposure carefully without reproducing the value. |
| **13. Working-tree integrity** — preserve owner work. | Compare before/after file inventory and hashes where appropriate; inspect tracked changes, untracked files, index, and out-of-scope paths. | Initial/final inventory, status, diff, hashes as appropriate; only approved files changed and original owner files remain intact. | Unexpected deletion, overwrite, mutation, staging, or unaccounted file change. Stop and seek owner direction; do not restore automatically. |
| **14. Git commit** — ensure any authorized local commit contains approved content only. | Apply Section 9, review pre-stage index, explicitly stage approved paths, inspect staged content/whitespace/confidentiality, verify commit inventory/id and post-commit status. | Owner authorization, staged and commit inventories, diff, commit identifier, final status; only approved documentation is committed. | Broad/unreviewed staging, unrelated content, missing authorization, sensitive content, or unverified post-commit state. Commit does not authorize remote actions. |

## 4. Baseline, inventory, and working-tree integrity

Before writes, record the repository root, branch, HEAD commit or absence of commits, remote configuration when relevant, tracked modifications, untracked files, staged index, existing documentation, and approved file scope. If an existing state differs materially from the owner's stated baseline or creates ownership uncertainty, stop before changing affected files and ask the owner.

Protect owner work throughout the task. Use inventories and SHA-256 comparisons where they materially establish that files were preserved. Do not revert, stash, reset, overwrite, delete, or automatically restore existing changes. At completion, compare initial and final inventories and report every intentional existing-file modification. Include untracked files in content and whitespace checks.

## 5. Functional and architectural evidence

Verify material claims against relevant source files and symbols, entry points, configuration, dependency manifests, tests, adapters/integrations, actual dependency direction, and implemented workflows. Record exact evidence sufficient for another reviewer to locate the basis. Identify disagreement among sources and distinguish intended behavior from current implementation.

Do not modify application implementation or tests to make them agree with documentation. Findings that call for remediation must be reported separately and require separate authorization. When a command or workflow is not executed, label its procedure as static-derived or unverified.

## 6. Diagram verification

Report independently: (a) semantic accuracy; (b) syntax validation; (c) rendering success; (d) SVG integrity and expected output inventory; (e) visual readability; and (f) documentation integration. Provide the command/tool version and output evidence for syntax/rendering, file and XML/SVG inspection for integrity, reviewer/method for visual inspection, and links/reference review for integration. Apply all modeling, PlantUML, Graphviz, visual, and source/output requirements in the [UML diagram standard](uml-diagram-standard.md).

Report syntax, rendering, and automated SVG structural validation separately from visual review. For visual readability, distinguish direct visual inspection of the final SVG by the executing agent, owner-assisted inspection of the actual SVG, and PNG-proxy review. Owner-assisted PASS requires explicit owner confirmation naming the SVG files and hashes, with local hashes confirmed to match. A PNG proxy is supplementary and cannot establish that the final SVG was visually accepted.

Do not treat a successful render as proof of semantics or readability. Where Graphviz is required, identify the executable/version PlantUML actually used; shell resolution alone is insufficient. If a check is unavailable, report BLOCKED or NOT RUN with the reason.

## 7. Markdown and references

For every approved document, check valid relative links and existence of referenced documents, diagram source/render pairs, and important source paths. Review heading hierarchy, code fences, terminology, phase/status statements, whitespace, and contradictions across README, runbook, architecture documentation, audit, and diagrams as applicable. Check untracked files directly; `git diff --check` does not cover untracked content. Report the method and any unresolved references.

For every approved text output, inspect the file contents directly for unnecessary trailing spaces/tabs and extra blank lines at end of file, including tracked, untracked, and specifically approved ignored files. Do not rely only on diffs. Preserve one normal terminating newline. Preserve intentional Markdown hard-break whitespace and meaningful fenced-code content; inspect context before removing whitespace. Flag only whitespace that is unnecessary; any correction requires owner-authorized scope. Report intentional exceptions.

## 8. Safe operational and regression verification

Installation, startup, tests, and application execution require a task scope that permits them and a safety review. Before execution, consider production access, external API calls, database or filesystem writes, financial/patient/customer data, credentials, network access, dependency installation, elevated permissions, destructive actions, and resource consumption.

Use an existing isolated test environment where available and authorized. Do not connect to production or use live sensitive data unless explicitly authorized and necessary. Do not install dependencies or alter environments without authorization. Do not run an unsafe test solely to validate a document. Do not change application code/tests to address failures during documentation work. Record exact command, environment, scope, and observed result for anything reported as executed. A command inferred from source or prior documents is not verified execution.

## 9. Documentation-only commit verification

This section applies only if local commit work is separately authorized. Documentation acceptance alone does not authorize commit. The owner may provide one explicit authorization that clearly covers both acceptance and local commit permission.

Before staging, confirm the accepted documentation inventory and inspect current index and worktree. Stage only explicit approved paths; never use indiscriminate staging when unrelated changes could be included. Inspect staged name/status and full staged diff; run `git diff --cached --check` in addition to direct approved-file whitespace and EOF checks; verify references and sensitive content; and confirm only accepted documentation is staged. Obtain owner approval of the commit message or use an already approved convention. After the authorized local commit, verify and record its identifier, committed file inventory, and resulting Git status.

A local commit does not authorize push, pull request creation, merge, tag, release, visibility change, or deployment. Each remote/publication action requires separate explicit authorization.

## 10. Confidentiality verification

Inspect Markdown, diagrams, rendered SVG, logs or diagnostic excerpts included in documentation, and staged content when applicable. Look for credentials, tokens, private keys, personal data, financial/clinical/customer records, and proprietary operational details. Use context review and suitable local pattern scans only where authorized. Avoid echoing a discovered secret in reports.

Pattern scans have false positives and false negatives. A clean scan MUST NOT be described as proof that all confidential information is absent. State which files/methods were checked and any coverage limits. Discovery does not authorize rotation, deletion, history rewriting, remediation, or external access.

## 11. Completion reporting

The completion report MUST include:

1. Executive summary and completion status.
2. Approved scope and exclusions.
3. Repository baseline and final integrity state.
4. Verification categories, results, and supporting evidence.
5. Failures and blocking/nonblocking findings.
6. NOT RUN, BLOCKED, and NOT APPLICABLE checks with reasons.
7. Limitations, decisions, and assumptions.
8. Confidentiality review method and its limits.
9. Final file inventory and Git status.
10. Recommended next action and any owner approval required.

Do not claim comprehensive verification when checks were omitted. The [owner acceptance checklist](owner-acceptance-checklist.md) records owner decisions; verification results support, but do not replace, owner acceptance.

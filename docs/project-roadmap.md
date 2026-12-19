# Project roadmap

This roadmap describes toolkit development and status. A future phase's inclusion is not authorization to begin it. Each phase requires owner review at its approval gate. Phase 0 status is based on owner-reported verification. Phases 1–3 were accepted. The original three-prompt workflow completed an end-to-end repository pilot; four essential refinements were implemented and statically verified. The toolkit MVP is accepted and ready for normal use. Practical validation of the refined workflow will continue through normal repository documentation work. Future automation and enhancements are deferred.

## Phase 0 — Repository creation

- **Objective:** Create the GitHub repository and clone it locally.
- **Scope:** Repository creation and initial clone only.
- **Expected deliverables:** GitHub repository and local checkout.
- **Dependencies:** Owner setup of the repository and local Git access.
- **Acceptance criteria:** Owner reports the repository exists, is cloned, uses `main`, has origin configured, has no commits, and has no content beyond `.git`.
- **Status:** Complete, based on owner-reported verification.
- **Owner approval gate:** Owner confirms the baseline before Phase 1 writes begin.

## Phase 1 — Repository initialization and toolkit foundation

- **Objective:** Establish repository organization, objectives, boundaries, governance, and initial project documentation.
- **Scope:** Foundation documentation and minimal ignore rules only.
- **Expected deliverables:** Root README and AI instructions; project roadmap, runbook, toolchain notes, lessons learned; directory purpose READMEs; `.gitignore`.
- **Dependencies:** Verified Phase 0 baseline and owner-approved scope.
- **Acceptance criteria:** Approved foundation exists, is internally consistent and reviewed, and remains local and unstaged; no future-phase implementation is introduced.
- **Status:** Complete and accepted by the owner.
- **Owner approval gate:** Owner accepted the foundation before authorizing Phase 2. Changes remain subject to separate Git authorization.

## Phase 2 — Documentation standards

- **Objective:** Define repeatable quality and verification requirements for target-repository documentation.
- **Scope:** Develop `standards/documentation-standard.md`, `standards/uml-diagram-standard.md`, `standards/verification-standard.md`, and `standards/owner-acceptance-checklist.md`.
- **Expected deliverables:** Four reviewed standards covering content, diagrams, verification, and owner acceptance.
- **Dependencies:** Accepted Phase 1 foundation and owner-approved scope.
- **Acceptance criteria:** Standards are actionable, cross-referenced, consistent with the governance model, and validated for conflicts and ambiguity.
- **Status:** Complete and accepted by the owner.
- **Owner approval gate:** Owner accepted the standards before authorizing Phase 3. Git operations remain separately controlled.

## Phase 3 — Reusable master Codex prompts

- **Objective:** Make the audit, documentation generation, and commit workflows repeatable with explicit review gates.
- **Scope:** Develop `prompts/01-repository-audit.md`, `prompts/02-documentation-generation.md`, and `prompts/03-documentation-commit.md`.
- **Expected deliverables:** Three reusable prompts that reference applicable standards and define inputs, evidence handling, boundaries, and approval points.
- **Dependencies:** Accepted Phase 2 standards.
- **Acceptance criteria:** Prompts can be followed without implying target modification or Git authorization; they preserve owner work and separate audit, generation, and commit tasks.
- **Status:** Complete and accepted. The original three-prompt workflow completed an end-to-end repository pilot. Four essential refinements were later implemented and statically verified; execution validation of the refined workflow remains for normal repository documentation work.
- **Owner approval gate:** Owner selects and authorizes a target repository before Phase 4 pilot use.

## Phase 4 — Pilot validation

- **Objective:** Assess toolkit usability and quality on a second application repository.
- **Scope:** Apply approved standards and prompts; document findings and proposed refinements.
- **Expected deliverables:** Pilot assessment of accuracy, usability, completeness, repeatability, efficiency, and verification quality; approved toolkit refinements.
- **Dependencies:** Approved Phase 2 standards and Phase 3 prompts; explicit authorization for the selected target repository.
- **Acceptance criteria:** Assessment is evidence-based, target work is owner-approved, and issues and follow-up changes are recorded.
- **Status:** Original workflow pilot and approved essential refinements are complete; refined-workflow practical validation continues through normal repository documentation work.
- **Owner approval gate:** Owner selects the target and approves both pilot scope and any resulting target-repository changes.

## Phase 5 — PlantUML rendering automation

- **Objective:** Provide a reusable local utility for diagram validation and SVG rendering.
- **Scope:** Define requirements and, if approved, develop `render-plantuml.ps1` for syntax validation, SVG rendering, output verification, and safe failure handling.
- **Expected deliverables:** Requirements, utility documentation, and a reviewed PowerShell utility if approved.
- **Dependencies:** Accepted standards and pilot findings; available locally approved PlantUML and Graphviz tools.
- **Acceptance criteria:** Detailed requirements, supported inputs and outputs, failure behavior, and validation method are agreed and satisfied without network rendering or unsafe overwrites.
- **Owner approval gate:** Owner approves implementation requirements before executable script work begins.

**Status:** Deferred; future automation and enhancements are outside the accepted MVP.

## Phase 6 — Repository documentation assessment

- **Objective:** Assess documentation completeness across multiple local Git repositories.
- **Scope:** Determine requirements and implementation technology, then implement only if approved.
- **Expected deliverables:** Approved requirements and potentially a documented local assessment utility.
- **Dependencies:** Phase 1–4 experience and owner-approved multi-repository scope.
- **Acceptance criteria:** Assessment criteria, repository access boundaries, reporting format, and implementation technology are defined and reviewed.
- **Owner approval gate:** Owner approves requirements, technology, and access scope before implementation.

## Phase 7 — Optional documentation management application

- **Objective:** Decide whether a documentation management application adds sufficient value over the toolkit and utilities.
- **Scope:** Evaluate options, including Python or Streamlit, without presuming implementation.
- **Expected deliverables:** Written evaluation and recommendation; an application only under a separate approved project scope.
- **Dependencies:** Evidence from prior phases and an owner request to evaluate.
- **Acceptance criteria:** Evaluation compares value, maintenance, security, and complexity; any proposed application has separate requirements and approval.
- **Owner approval gate:** Owner explicitly authorizes any software implementation. This phase is optional and is not an approved implementation commitment.

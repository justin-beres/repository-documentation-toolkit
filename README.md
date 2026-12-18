# Repository Documentation Toolkit

## Overview

The Repository Documentation Toolkit is a reusable, owner-controlled method for understanding software repositories and producing documentation that can be checked against implementation evidence. It is being developed from a successful documentation pilot and is intended to work across languages, frameworks, architectures, and repository sizes.

## Problem

Repository documentation is often missing, outdated, or based on assumptions rather than implemented behavior. Ad hoc audits can also miss architectural relationships, blur the line between current and planned behavior, or make unsafe changes to a target repository. This project establishes repeatable standards and review gates for accurate documentation work.

## Objectives

- Explain implemented functionality, architecture, dependencies, and runtime behavior from repository evidence.
- Identify documentation gaps and produce accurate, maintainable technical documentation.
- Select, validate, render, and review architecture or behavior diagrams where useful.
- Preserve software behavior and owner work while documenting a target repository.
- Make owner review explicit before documentation generation is accepted or committed.
- Keep target-specific documentation in its own repository and maintain consistent documentation practices across projects.

## Intended users and repositories

The toolkit is for repository owners and developers, including people using an AI-assisted development environment. It is intended for software repositories of different sizes, languages, frameworks, architectural styles, and maturity levels. Python and Streamlit repositories are initial use cases, not restrictions.

## Capabilities

**Implemented and accepted in Phases 1–2:** repository organization, project boundaries, governance principles, a phased roadmap, an intended operating model, toolchain notes, generalized pilot lessons, and four documentation standards covering documentation content, UML diagrams, verification, and owner acceptance.

**Accepted in Phase 3:** three reusable AI-assisted audit, documentation generation/verification, and documentation-only commit prompts. They have not yet been validated on a target repository.

**Planned:** validation on a second application; optional local PlantUML rendering and multi-repository documentation assessment utilities; and an evaluation of an optional documentation management application. These capabilities are not yet implemented.

## Intended workflow

1. Audit the target repository read-only and record evidence about its code, configuration, dependencies, and behavior.
2. Identify documentation gaps and propose an evidence-based documentation scope.
3. Obtain owner approval of scope before generating or changing target documentation.
4. Draft target documentation and appropriate diagrams with sources retained alongside rendered outputs.
5. Validate links, claims, diagram syntax and rendering, and consistency against implementation evidence.
6. Obtain owner acceptance, then stage only explicitly approved documentation files for a documentation-only commit. Push or publish only with separate authorization.

This describes the intended workflow. Accepted standards are available in [`standards/`](standards/README.md), and accepted Phase 3 prompts are available in [`prompts/`](prompts/README.md). The prompts have not been pilot-validated; supporting automation is not implemented.

## Repository organization

- `docs/` — project roadmap, operating runbook, toolchain notes, and generalized lessons.
- `prompts/` — reusable AI-assisted workflow prompts for owner review and future validation.
- `standards/` — documentation, UML diagram, verification, and owner acceptance standards.
- `scripts/` — future supporting developer utilities, if approved and justified.
- `AGENTS.md` — durable instructions for AI-assisted work in this repository.

This toolkit is not a central store for documentation belonging to other repositories. Target-specific outputs stay in the target repository.

## Approval and governance

The owner reviews and approves the proposed documentation scope before generation, reviews the resulting documentation before acceptance, and explicitly approves the files eligible for staging. Only those approved documentation files may be staged for a documentation-only commit. Staging, committing, pushing, publishing, installing tools, changing target repositories, or implementing later phases require authorization appropriate to that action. Existing modified and untracked owner files must be preserved.

Documentation must distinguish implemented, planned, inferred, and unverified behavior; cite concrete repository evidence; avoid confidential data and credentials; and remain maintainable as software changes. Diagram selection should fit the system and documentation need, and diagrams should be locally validated and visually reviewed when produced.

## Status and roadmap

Phase 0 repository creation is complete based on owner-reported verification. Phases 1, 2, and 3 are accepted. Phase 4 validation remains pending; the toolkit has not been pilot-validated on a second repository. Optional rendering and assessment utilities (Phases 5–6) and application evaluation (Phase 7) follow.

See the [project roadmap](docs/project-roadmap.md), [operational runbook](docs/runbook.md), [toolchain notes](docs/toolchain.md), and [lessons learned](docs/lessons-learned.md). Directory intentions are described in [prompts](prompts/README.md), [standards](standards/README.md), and [scripts](scripts/README.md).

The accepted Phase 2 standards are [documentation](standards/documentation-standard.md), [UML diagrams](standards/uml-diagram-standard.md), [verification](standards/verification-standard.md), and the [owner acceptance checklist](standards/owner-acceptance-checklist.md). The Phase 3 prompts operationalize these requirements but do not grant operational authorization.

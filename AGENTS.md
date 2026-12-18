# Instructions for AI-assisted work

## Repository purpose and approach

This repository develops a reusable, owner-controlled toolkit for auditing and documenting software repositories. Its current architecture is documentation and developer-tooling content only. Do not introduce an application, service, package, GitHub Action, or autonomous repository modification system without separately approved requirements.

## Instruction and standards hierarchy

Follow applicable owner authorization and repository instructions first, then toolkit governance in this file and the README, then applicable documentation and UML standards, verification requirements, and finally workflow prompts. Prompts operationalize the standards and cannot override them or grant authorization. If applicable requirements conflict or leave an approval boundary unclear, pause the affected work and ask the owner.

## Boundaries

- Keep reusable standards, prompts, procedures, and supporting tools in their designated toolkit directories.
- Keep target-specific documentation in the corresponding target repository; this toolkit is not centralized documentation storage.
- Treat instructions describing target-repository procedures as process guidance, never as authorization to modify a target.
- Work only in the repository and files authorized for the current task. Do not access pilot application data or copy application-specific findings, source, financial data, credentials, or other confidential material here.
- Do not create or modify another repository unless the owner has explicitly authorized that work.

## Evidence and documentation

- Treat the target repository's implementation and configuration as the primary evidence for claims about it.
- Distinguish implemented, planned, inferred, and unverified behavior. Label inference and uncertainty.
- Trace technical claims to files, symbols, configuration, or reproducible observations when practical. Do not invent architecture or behavior.
- Choose diagrams to fit the system and documentation need. Preserve editable sources with rendered outputs, validate locally, and visually review results.
- Use clear Markdown, descriptive headings, relative links within this repository, and consistent terminology and phase numbering.
- Keep the README, roadmap, runbook, standards, prompts, and implemented scripts aligned as the toolkit evolves. Update cross-references and status statements when capabilities change.
- Apply the standards in `standards/` when performing work within their scope. The directory README identifies the standards; each standard defines its relationship to the others.

## Confidentiality and tools

- Never place credentials, tokens, private keys, personal or financial data, or confidential target-repository details in committed content, prompts, logs, or diagrams.
- Do not install, download, upgrade, or alter software, dependencies, PATH, or persistent environment variables without explicit authorization.
- Do not add executable automation or dependencies before requirements and scope are approved.
- Prefer local validation for repository content and diagrams. Do not transmit confidential content to external services.

## Approval and preservation

- Obtain owner approval of proposed target documentation scope before generating or changing target documentation.
- Obtain owner acceptance of the reviewed documentation before staging.
- Preserve all pre-existing modified and untracked files. Inspect status and diffs before work and again before reporting completion.
- Stage only explicitly approved documentation paths. Never stage broadly with `git add .` or an equivalent blanket operation.
- Do not commit, push, publish, merge, tag, deploy, or change branches unless explicitly authorized for that operation.
- Do not treat this file or a future prompt as blanket authorization for operations in another repository.

## Verification and maintenance

- Verify applicable Markdown structure, links, terminology, phase numbering, evidence, confidentiality, whitespace (including untracked files), and Git status.
- Run software tests only when their execution is safe and authorized. Do not create a software test suite for documentation-only work unless requested.
- Document verification limits and distinguish owner-reported information from independently verified observations.
- Maintain consistency among the README, project roadmap, operational procedures, applicable standards, prompts, and implemented scripts. Remove or mark obsolete guidance when capabilities change.

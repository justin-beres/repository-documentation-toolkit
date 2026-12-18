# Lessons learned

The lessons below generalize the initial documentation pilot without carrying over its application-specific code, audit findings, financial information, or operational details. They are guidance for toolkit development, not a claim that every point has been validated across repository types.

## Established by the initial pilot

1. Audit implemented software before generating documentation.
2. Treat the actual repository as the primary source of truth.
3. Distinguish implemented, planned, inferred, and unverified functionality.
4. Do not assume a particular architectural style.
5. Select diagrams according to repository complexity and documentation needs.
6. Distinguish static dependencies from runtime interactions.
7. Apply UML semantics correctly.
8. Retain editable diagram sources alongside rendered outputs.
9. Perform local syntax validation and visual inspection.
10. Avoid transmitting confidential diagrams to external rendering services.
11. Preserve existing modified and untracked owner files.
12. Verify documentation links and references.
13. Perform tests only when execution is safe and authorized.
14. Separate documentation work from technical remediation.
15. Protect credentials and confidential information.
16. Require explicit approval before documentation generation and committing.
17. Stage only explicitly approved documentation files.
18. Do not push or publish without separate authorization.
19. Preserve historical audit findings while recording subsequent resolution status.
20. Maintain documentation as part of ongoing software development.

These points were demonstrated or adopted during the initial pilot workflow. Their general usefulness is a starting basis for the toolkit, not evidence of equal effectiveness in every language, architecture, or organization.

## Recommendations requiring further validation

- Determine which evidence formats, diagram types, and verification checks work well across different repository sizes and languages.
- Validate how to record historical findings and resolution status without making obsolete claims appear current.
- Assess whether reusable prompts improve repeatability and efficiency without weakening owner review.
- Define safe, useful tests for documentation work in repositories with different build and test systems.
- Refine acceptance measures through a second-repository pilot before treating them as broadly proven.

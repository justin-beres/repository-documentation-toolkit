# Toolchain

This toolkit currently contains documentation only. The tools below support authoring or are anticipated for future documentation work; their mention does not require installation or authorize changes to a machine. No tools, dependencies, PATH entries, or persistent environment variables were changed for Phase 1.

## Anticipated tools

- **Git:** Inspect repository state and, after owner approval, manage documentation-only changes.
- **Markdown:** Author and review portable GitHub-compatible documentation.
- **Codex or equivalent AI-assisted development environment:** Assist with evidence collection, drafting, and consistency checks while following owner approval gates.
- **PowerShell:** Anticipated for the optional local PlantUML renderer and repository assessment tooling.
- **Java and PlantUML:** Validate diagram source and render diagrams locally.
- **Graphviz:** Layout support used by PlantUML for relevant diagram types.
- **SVG-compatible viewer:** Inspect rendered SVG diagrams visually.

## Owner-reported baseline

The owner reports a prior local documentation-pilot environment with Windows 11, PowerShell 7.6 or later, Eclipse Temurin OpenJDK 21.0.8, Graphviz 13.1.2, and PlantUML 1.2026.10. The reported PlantUML JAR path is `%LOCALAPPDATA%\Tools\PlantUML\1.2026.10\plantuml.jar`; its reported SHA-256 is `e9bc9e6b2eb715e8c0c929f3dcb5fc1923be13f37599b09c293c66d354e88686`. These versions are a validated baseline, not the only supported versions.

## Read-only verification for this session

| Check | Result |
| --- | --- |
| Git | Verified: `git version 2.51.2.windows.1`. |
| PowerShell | The active shell reports Windows PowerShell `5.1.26100.10248`. A PowerShell 7 command alias was present but could not be executed; no usable PowerShell 7 version was independently verified. |
| Java | Verified: Eclipse Temurin OpenJDK `21.0.8+9-LTS`. |
| Graphviz command | Verified: `dot` resolves to `C:\Program Files\Graphviz\bin\dot.exe`, version `13.1.2 (20250808.2320)`. |
| PlantUML JAR | Present at the owner-reported expanded path `C:\Users\jbere\AppData\Local\Tools\PlantUML\1.2026.10\plantuml.jar`. |
| PlantUML version | Verified by running the JAR: `1.2026.10`, build `a00edda`, dated `2026-11-11`. |
| SHA-256 | Verified with `certutil`: `e9bc9e6b2eb715e8c0c929f3dcb5fc1923be13f37599b09c293c66d354e88686`, matching the owner-reported checksum. |
| PlantUML/Graphviz integration | `java -jar ... -testdot` reported installation and file generation OK, but identified Graphviz `2.44.1 (20200629.0846)`, while the directly resolved `dot` is `13.1.2`. The integration test therefore used or discovered a different Graphviz executable/version; alignment was not verified. |

The session reports Windows through its PowerShell environment, but Windows 11 itself was not independently verified. The environment's `%LOCALAPPDATA%` was redirected to a sandbox path, so the owner-reported JAR was checked using its expanded path. No PlantUML diagram file was generated as part of toolchain verification. Verification was read-only.

## Compatibility and limitations

Later phases should specify supported version ranges based on actual validation rather than requiring only the reported baseline. Before rendering diagrams, verify which Java, PlantUML, and Graphviz executables are used and test their integration locally. Missing or conflicting prerequisites should be reported; do not download, install, upgrade, or alter environment configuration without authorization. Executable binaries are not to be stored in this repository.

The [UML diagram standard](../standards/uml-diagram-standard.md) defines required local validation and rendering evidence. In particular, confirm the Graphviz executable that PlantUML actually uses; the Phase 1 session observed a version discrepancy between PlantUML's `-testdot` output and the shell-resolved `dot` command. No environment change is authorized by that requirement.

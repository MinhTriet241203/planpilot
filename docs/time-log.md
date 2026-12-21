# Time log

Minutes are upper bounds from chat timestamps until replaced with actual hands-on time.
"Est. unassisted" is my own guess at doing it without AI, not a measurement.

| Date | Task | Min | AI-assisted | Est. unassisted (min) | Notes |
|---|---|---|---|---|---|
| 2026-12-21 | Planning: project scoping, 30%/50% claim prep, week-by-week plan | 110 | Yes | | Before repo work started |
| 2026-12-21 | Repo layout, .gitignore, .env.example | 3 | Yes | 5 | |
| 2026-12-21 | Folder-creation script and PowerShell write error | 10 | Yes | 30 | UnauthorizedAccessException on file write. Resolution: ___ |
| 2026-12-21 | ADR 0001 and version baseline check | 10 | Yes | 60 | Versions verified by search, not memory |
| 2026-12-21 | plan.schema.json v0.1 and Maven poms, first build | 30 | Yes | | |
| 2026-12-22 | Maven build fixes | 25 | Yes | 30 | See defect notes below |

Total (upper bound): 243 min, of which 133 min is project setup.

## Defects in AI-generated output (for the case study)
- Parent pom listed planpilot-core in dependencyManagement, causing a self-reference error. AI error.
- BOM import warning: cause: user deleted <dependencyManagement> (file edit or Maven version).
- Anthropic SDK 3.25.0: could not be confirmed by search; outcome: 3.25.0 confirmed on Maven Central
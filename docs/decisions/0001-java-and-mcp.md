# 0001: Java for the agent, MCP server, and eval harness

Status: Accepted, 2026-12-21

## Context
PlanPilot has three parts: an MCP server, a Claude-driven agent, and an eval
harness that scores generated plans against gold plans. Python is the common
default for AI and eval work. I needed to choose one language or split them.

## Decision
Use Java 21 for all three parts, in one multi-module build. Scorer output is
written as plain JSON/CSV so any analysis tool can consume it.

## Reasons
1. One shared Plan model. The scorer uses the same classes and schema
   validation as the agent and MCP server, so a Python scorer cannot drift
   from the Java types.
2. Reuse of deterministic logic. Dependency-edge scoring and critical-path
   checks already exist in planpilot-core. A Python harness would
   reimplement them, and any mismatch would corrupt the scores.
3. One toolchain. One build, one CI job, one setup command for a fresh clone.
4. The scoring needs are modest. At 10 to 20 notes, scoring is set matching
   and arithmetic. It does not need pandas or notebooks.
5. Fit with my experience. I am fastest in Java/Spring, and the project has a
   4-week budget alongside full-time work. This is a weaker reason on its own,
   but a legitimate one under a time limit.

## Trade-offs accepted
- Python has richer eval tooling, LLM-judge libraries, and analysis notebooks.
- Java AI tooling is younger and changes quickly, so rough edges are expected.
- More verbose code for the scorer.

## Revisit if
- I need statistical analysis or judge frameworks that are impractical in Java.
- SDK problems cost more than half a day in a week. In that case, move only
  the analysis step to Python and keep scoring in Java.

## Baseline (as of 2026-12-21; pinned in the build file)
- Java: 21
- Spring AI: 2.1.1
- MCP Java SDK: 2.2.0 (managed by Spring AI)
- Anthropic Java SDK: 3.25.0
- Spring Boot: <required version per Spring AI 2.1 upgrade notes>
- MCP protocol mode: <MODERN or legacy, will be decided in week 2>
- Jackson used in planpilot-core: <2.x or 3.x, will be decided in week 1>
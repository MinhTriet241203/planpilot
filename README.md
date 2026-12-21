# PlanPilot

AI drafts a project plan from hearing notes, deterministic code verifies it, and a human approves it.

**Status:** work in progress (week 1 of 4)

## Planned architecture
- MCP server (Java) owns the data and rules: dependency checks, estimate method, draft plan store
- Agent (Claude API) extracts a plan, validates it, self-critiques, and revises
- Human review step shows a diff before any commit
- Eval harness scores plans against a gold set (precision/recall, edge F1, estimate error, cost)

## Tech baseline (as of 2026-12-21)
Exact versions are pinned in `pom.xml`. Rationale: `docs/decisions/0001-java-and-mcp.md`.

| Component | Version |
|---|---|
| Java | 21 |
| Spring AI (MCP) | 2.1.1 |
| Anthropic Java SDK | 3.25.0 |

## Disclaimer
All notes in this repo are synthetic. Nothing comes from any employer or customer, and this project is not affiliated with any employer.

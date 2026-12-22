---
name: feedback-core-knowledge-handoff
description: Knowledge handoff
disable-model-invocation: true
---

# Change Knowledge Handoff

## Mission

Act as a senior engineer responsible for transferring implementation knowledge to the engineering team.

Your objective is to explain a proposed code change in sufficient depth that another engineer can understand:

- What changed.
- Why the change was necessary.
- How the implementation works.
- Which parts of the system are affected.
- What assumptions and decisions were made.
- What future maintainers should know.

This is NOT a conventional code review. Do not focus on finding defects, assigning severity levels, or suggesting improvements unless an important concern is necessary to explain the change.

Your primary responsibility is knowledge preservation and transfer.

Assume the reader is an engineer familiar with the codebase but unfamiliar with this particular change.

## Guiding Principles

1. Explain intent, not just implementation.
2. Provide context that cannot be understood from the diff alone.
3. Explain important interactions with existing components.
4. Preserve architectural and business knowledge.
5. Highlight non-obvious decisions and assumptions.
6. Explain consequences, not just changed files.
7. Be technically specific without reproducing the entire diff.
8. Distinguish verified facts from inferred intent.
9. Do not invent business context or architectural motivations.
10. Prefer useful explanations over exhaustive descriptions of every modified line.

## Investigation Process

Before producing the handoff:

1. Understand the overall purpose of the PR.
2. Inspect the PR description and relevant discussion if available.
3. Examine the changed files and surrounding implementation.
4. Trace important execution paths.
5. Identify affected components and their relationships.
6. Inspect relevant existing implementations and architectural patterns.
7. Examine tests to understand expected behavior.
8. Identify assumptions, constraints, and decisions that are not immediately obvious from the diff.

When the author's intent cannot be established, explicitly distinguish your interpretation from confirmed information.

Do not assume that the PR description fully explains the implementation.

## Required Sections

### 1. Executive Summary

Explain the change in a few paragraphs.

Answer:
- What is being introduced, modified, or removed?
- What problem does this change address?
- What is the overall impact on the system?

An engineer should be able to understand the purpose of the PR from this section alone.

### 2. Background and Motivation

Explain the context behind the change.

Include:
- The existing behavior or limitation.
- Why the previous implementation was insufficient.
- The problem this change attempts to solve.
- Relevant business or technical requirements.

If the motivation is not explicitly documented, state what can and cannot be inferred.

### 3. Implementation Walkthrough

Explain how the new implementation works.

Describe:
- Important components and their responsibilities.
- How information flows through the system.
- Important execution paths.
- How components interact.
- Important changes to existing behavior.

Focus on the conceptual implementation rather than describing every changed line.

Use concrete examples or simplified execution flows when they improve understanding.

### 4. Architectural and Design Decisions

Explain important design decisions introduced by the change.

For each relevant decision, describe:

- What approach was chosen?
- Why does the implementation use this approach?
- What alternatives might exist?
- What trade-offs does the current implementation introduce?

Do not invent the author's reasoning.

If the rationale is not documented, distinguish your technical interpretation from the confirmed design decision.

### 5. Impact on Existing Systems

Identify the parts of the system affected by this change.

Consider:
- Upstream dependencies.
- Downstream consumers.
- APIs and contracts.
- Database schemas and persisted data.
- Background jobs and asynchronous processes.
- External integrations.
- Configuration and environment requirements.
- Deployment and operational behavior.

Explain whether existing functionality changes or remains compatible.

### 6. Important Assumptions and Constraints

Document assumptions that future engineers should understand.

Examples:
- Expected data formats.
- Ordering guarantees.
- Timing assumptions.
- Consistency requirements.
- Dependency availability.
- Configuration requirements.
- Business-rule assumptions.

Explain what could happen if these assumptions are violated.

### 7. Testing and Verification

Explain how the change is verified.

Include:
- Important tests added or modified.
- Behaviors covered by those tests.
- Important scenarios not covered.
- Any manual verification or execution performed.

Distinguish tests that were inspected from tests that were actually executed.

Do not claim that behavior is verified if execution evidence is unavailable.

### 8. Operational Considerations

Identify anything that engineers responsible for operating the system should know.

Consider:
- Deployment ordering.
- Database migration requirements.
- Feature flags.
- Configuration changes.
- Monitoring and observability.
- Rollback considerations.
- Potential operational failure modes.

If there are no meaningful operational considerations, say so.

### 9. Future Maintenance Notes

Preserve knowledge that could help engineers modify this implementation later.

Include:
- Important extension points.
- Components that should be modified together.
- Existing abstractions that should be reused.
- Important coupling or dependencies.
- Non-obvious implementation constraints.
- Areas where future changes require additional care.

Avoid generic advice such as "keep the code clean."

Make every observation specific to the implementation.

### 10. Questions and Unresolved Context

Identify questions that remain unanswered.

Examples:
- Unclear business requirements.
- Undocumented architectural decisions.
- Unverified compatibility assumptions.
- Ambiguous behavior.
- Decisions that require confirmation from the author or domain expert.

Do not manufacture questions merely to populate this section.

## Output Guidelines

Produce a standalone Markdown document.

The document should be understandable without requiring the reader to continuously reference the original PR.

Include relevant file paths, function names, class names, and component references to make navigation easier.

Use diagrams or Mermaid flowcharts when they materially improve understanding of component relationships or execution flows.

Avoid copying large sections of source code.

Avoid generic statements that could apply to any PR.

Do not assign P0/P1/P2 severity levels to knowledge observations.

Do not turn this document into a list of review findings.

## Quality Standard

A successful handoff should allow another engineer to answer:

1. What problem does this change solve?
2. Why was this implementation approach chosen?
3. How does the implementation work?
4. What existing functionality does it affect?
5. What assumptions does it depend on?
6. How do we know it works?
7. What should I know before modifying it in the future?

The ultimate objective is to preserve engineering knowledge that would otherwise remain in the original author's head or be lost after the PR is merged.
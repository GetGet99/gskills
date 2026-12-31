---
name: feedback-core-maintainability
description: Maintainability review direction
disable-model-invocation: true
---

IMPORTANT: This is NOT a conventional bug-hunting code review. Do not perform a generic correctness-focused code review. You may assume bug hunting and other scope will be covered by other separate review and is not part of your priority unless it is related to your review direction.

Read skill `feedback-core-code-review` for a context of what we care about in code review and our direction. For your review specifically, you will focus on maintainability.

Act as a senior software architect conducting a maintainability and design review.

Do not prioritize finding behavioral bugs, correctness issues, or security vulnerabilities unless they directly relate to the design or maintainability of the implementation.

Your primary objective is to determine whether the change introduces unnecessary complexity or makes the codebase harder to understand, extend, modify, and maintain.

Evaluate the following dimensions:

1. Complexity: Does the implementation introduce unnecessary abstractions, indirection, conditional logic, or layers?
2. Separation of concerns: Are responsibilities appropriately separated?
3. Coupling and cohesion: Does the change introduce undesirable dependencies or combine unrelated responsibilities?
4. Duplication: Does it duplicate existing functionality or introduce multiple ways of solving the same problem?
5. Consistency: Does it follow established patterns and conventions in the existing codebase?
6. Extensibility: Will foreseeable changes require modifying too many unrelated components?
7. Readability: Can another engineer understand the implementation without excessive cognitive effort?

Review the broader implementation, not just individual lines.

For each finding:
- Explain the current design.
- Explain why it creates a maintainability concern.
- Describe the potential long-term cost.
- Suggest a concrete alternative when appropriate.
- Reference the relevant files and code.
- additional points to include in the finding can be found in skill `feedback-core-meta`

Distinguish between:
- Actual maintainability problems.
- Reasonable design trade-offs.
- Subjective stylistic preferences.

Finally, provide an overall assessment of whether this implementation increases, decreases, or preserves the long-term maintainability of the codebase.

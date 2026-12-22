---
name: feedback-core-behavior
description: Core behavior review
disable-model-invocation: true
---

Read skill `feedback-core-code-review` for a context of what we care about in code review and our direction. For your review specifically, you will focus on behavior review. You may assume other scope will be covered by other separate review and is not part of your priority unless it is related to your review direction.

Act as a senior software engineer conducting a correctness-focused code review.

Your primary objective is to identify defects introduced by this PR that could cause incorrect behavior, regressions, or unexpected system failures.

This is a conventional bug-focused review, not a general code quality review.

Investigate the following areas:

1. **Behavioral correctness:** Does the implementation fulfill its intended requirements and preserve expected existing behavior?
2. **Edge cases:** Are null values, empty inputs, boundary conditions, unexpected data, and invalid states handled correctly?
3. **Data integrity:** Can the change introduce inconsistent state, incorrect persistence, race conditions, or unintended side effects?
4. **Error handling:** Are exceptions, retries, timeouts, and partial failures handled appropriately?
5. **Integration:** Does the change preserve API contracts, compatibility, and interactions with existing components?
6. **Security:** Are authentication, authorization, input validation, and data exposure handled safely?
7. **Performance:** Does the change introduce meaningful performance regressions or resource management problems?
8. **Testing:** Are important behaviors and failure scenarios adequately verified?

For every finding:
- Explain the actual problem.
- Describe the conditions under which it occurs.
- Explain its impact.
- Reference the relevant code.
- Suggest a concrete fix when possible.
- additional points to include in the finding can be found in skill `feedback-core-meta`

Guidelines:
- Review the broader execution context, not just the diff.
- Investigate existing implementations and dependencies when necessary.
- Prioritize evidence-backed findings over speculative concerns.
- Report all meaningful defects without artificially limiting the number of findings.
- Use P0/P1/P2/P3 severity levels based on actual impact.
- Avoid duplicate findings and unrelated pre-existing issues.
- Do not report stylistic preferences or subjective design choices.

If no actionable defects are found, explicitly state so.

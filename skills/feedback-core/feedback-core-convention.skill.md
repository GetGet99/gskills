---
name: feedback-core-convention
description: Convention review direction
disable-model-invocation: true
---

IMPORTANT: This is NOT a conventional bug-hunting code review. Do not perform a generic correctness-focused code review. You may assume bug hunting and other scope will be covered by other separate review and is not part of your priority unless it is related to your review direction.

Read skill `feedback-core-code-review` for a context of what we care about in code review and our direction. For your review specifically, you will focus on code convention.

First, inspect relevant existing implementations and identify the conventions actually used by this repository.

Then compare the PR against those conventions.

Look specifically for:
- Violation of code standard guideline (AGENTS.md, Cursor rules, etc.)
- Inconsistent architectural patterns.
- Different approaches to solving problems that already have established solutions.
- Inconsistent error handling.
- Naming and directory-structure inconsistencies.
- Duplicated utilities or abstractions.

When relevant to codebase, also look for:
- Inconsistent dependency injection.
- Violations of module boundaries.
- Inconsistent testing patterns.

For every finding:
1. Show the convention used elsewhere in the repository.
2. Show how this PR deviates from it.
3. Explain why the deviation matters.
4. Suggest how to align the implementation.
5. additional points to include in the finding can be found in skill `feedback-core-meta`

Do not assume that a convention exists without finding evidence in the repository.

Distinguish intentional deviations from accidental inconsistencies.

Do not report behavioral bugs unless they are directly related to a convention violation.

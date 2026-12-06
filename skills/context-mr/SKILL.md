---
name: context-mr
description: Use the skill only when user invoke context-mr directly
disable-model-invocation: true
tags:
- mr-diff
---

Gather MR context with `mr-diff` CLI (see also `agents-mr-diff` skill) and use the context gathered to help with user instruction after.

1. Gathers the list of files changed
2. Infer which files in the diff may be relevant to the user, read their diffs.
3. With the additional MR context, you can do or answer what user asks for

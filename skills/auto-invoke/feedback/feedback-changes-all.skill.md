---
name: feedback-changes-all
description: Gather feedback from all different lens
disable-model-invocation: true
---

Review feedback from all changes in the MR.

Review Scope: MR context with `mr-diff` CLI (see also `agent-mr-diff` skill). With more or less if user provide any additional instruction on this.

Delegate review to 3 different subagents to review on these scope
- Behavior (skill: `feedback-core-behavior`, filename: `feedback-behavior.md`)
- Maintainability (skill: `feedback-core-maintainability`, filename: `feedback-maintainability.md`)
- Code Convention (skill: `feedback-core-convention`, filename: `feedback-convention.md`)

File name writes to the workspace/working directory root (sometimes different from git root). Do check file name first if they already exists. If those already exists, use a different name by adding some numbers after file name.

Prompt Template:

```markdown
Review the changes in {scope} scope. Use skill {skill} for review guidance

Review Scope: {review-scope}

Write to file: {filename}
```
- `review-scope`: above. "MR context with `mr-diff` CLI (see also `agent-mr-diff` skill)" if not overridden by user and adjust as user ask for other scope.
- `scope`: Behavior, Maintainability, or Code Convention
- `skill`: in the bracket above
- `filename`: in the bracket above with my notes above. Prefer to expand the full path so the agent understand where to write to

If your harness provides a review subagent, prefer a generic subagent instead as we have different view of what code review is like. (Ref: `feedback-core-code-review` skill)

Delegate to another subagent to prepare a knowledge handoff document.

```markdown
Prepare a knowledge handoff document. Write to {filename}
Use skill `feedback-core-knowledge-handoff` for guidedance of knowledge handoff.

Change scope: {review-scope}
```
- `review-scope`: above. "MR context with `mr-diff` CLI (see also `agent-mr-diff` skill)" if not overridden by user and adjust as user ask for other scope.
- `filename`: `change-knowledge-handoff.md`. Prefer to expand the full path so the agent understand where to write to. and note similar tiebreak on file name collision above

After delegating, wait for subagents to finish. Don't start reviewing yourself. Report when all done.

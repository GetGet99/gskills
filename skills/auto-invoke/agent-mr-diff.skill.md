---
name: agent-mr-diff
description: Use this skill before invoking mr-diff command in any workflow or if other skill mentioned mr-diff CLI
---

`mr-diff` provides the GitLab diff style on a merge request. It factors in Git untracked changes, staged changes, and any commits that are not part of merge base.

Merge base is set by the user when they setup the branch. You may assume it is already correctly set by the user. Unless the user instruct otherwise, do not attempt to change the merge base yourself. Merge base is stored in MR utilities rather than managed by git `mr base`.

To learn more about how to use, you can use `mr-diff --help`. Two commands you will need are:

- `mr-diff list` - Show the list of files chanegd across entire MR
- `mr-diff file <file>` - Show the change of that specific file

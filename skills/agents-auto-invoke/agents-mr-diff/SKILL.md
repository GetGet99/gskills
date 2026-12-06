---
name: agents-mr-diff
description: use this skill when `mr-diff` CLI is mentioned. This skill contains instruction and what `mr-diff` is.
disable-model-invocation: false
tags:
- mr-diff
---

`mr-diff` presents the diff across working tree changes, staged changes, and all commits until merge base.

How it works: user manages merge base separately with `mr base` command. You may assume it is set correctly. Avoid running `mr` CLI yourself unless user asks you to do so.


`mr-diff list` - Gather list of files changed relative to merge base
`mr-diff file <path>` - Get the diff of the given file relative to merge bas3

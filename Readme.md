# gskills

my skills and rules

this repo basically store most of my skills that I am open sourcing

disclaimer: they are very opinionated

## how to use

I compile them with [dotagents](https://github.com/GetGet99/dotagents) but you can also copy them if you want to to your skills folder of favorite harness

you will need my [mr-diff and mr utilties](https://github.com/GetGet99/utilities/) though for some skills to be useful.

## what's inside

some rules to make the agent run faster and better in my opinion and that fits my workflow such as
- no code comments
- no automatic git mutation
- no revision residue - when i ask for a change don't leave a note in code saying that i ask for a change
- rule version of ["priciple-subtract-before-you-add"](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-subtract-before-you-add/SKILL.md) from pstack cuz honestly that's a good one

most skills must be manually invoked. most rules are there automatically.

```
/feedback-changes-all                       # review the changes of the MR
/context-mr [regular chat message]          # give context of what changes have been made so far on the MR
```

MR here means scope given by `mr` and `mr-diff` command. essentially, if you work on a branch, agent knows what change you make so far

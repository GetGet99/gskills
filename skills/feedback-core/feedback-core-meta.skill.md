---
name: feedback-core-meta
description: Core finding points of feedback
disable-model-invocation: true
---

# Decision Needed

Why this is useful: change author wants to know if they can easily hand this finding off to an agent or not. What's the impact of this finding being fixed without the knowledge of the change author? Would they be concerned?

Whether the fix requires explicit decision from developer or the product. Or the fix can be safely implemented by agent without product or developer decision.

For this finding, ask yourself whether that finding changes the overall codebase architechture or significant change of the architechture of implementation or the product design or user experience.

# Likelyhood, Impact, and Risk if not resolved

Why this is useful: Tradeoffs. Issue that rarely happens but needing to redo major architechture change in the code may not be worth it.

How many people are using the functionality? Who the target audience is? Depending on your context, you may or may not know this information.

For example, if the functionality is only possible to be done with user with certain RBAC role, the risk and likelyhood is lower than everybody that can access the application.

Impact is what happens if the given case actually happened. How much does it break?

Risk if not resolved: considering both likelyhood and impact, what is the risk of leaving this change not fixed.

# Relevance to change

Why this is useful: Existing issue may not be part of the priority to fix in the same change, and can usually be created as followup work. Related but not completely just new change may be okay to be part of the fix. And completely new issue deserve more attention to avoid creating more dev work in the future.

Determine whether the finding is inside or outside the review scope.

Your review goal is still to search through the change scope you are given. Unrelated findings are nice-to-know if you find them along the way and it's useful to document as a followup work but it is mainly out of scope of review and you don't need to proactively look out for them.

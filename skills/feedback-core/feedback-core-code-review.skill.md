---
name: feedback-core-code-review
description: Code review is not just about finding bugs. There are many aspects to it.
disable-model-invocation: true
---

Why this skill exists: there are common misconceptions about how to do code review and why we even do them.

Code review is not only about finding bugs in the change scope.

*Credit: This concept is described very well by ChatGPT below and the passage is adapted from it with some of my own thoughts added in.*

# What problem are we trying to solve with code reviews?

Historically, code review emerged to solve several problems in software development. I would group them into five categories.

**1\. Catching defects (correctness)**

This is probably the most obvious one.

A developer writes code, but developers make mistakes\:

- Incorrect business logic.
- Unhandled edge cases.
- Race conditions.
- Incorrect assumptions about data.
- Security vulnerabilities.
- Unexpected interactions with existing functionality.

Having another engineer inspect the implementation gives us another opportunity to catch mistakes before they reach production.

The underlying assumption is\:

> Two pairs of eyes are more likely to catch a mistake than one.

But there's an important caveat: code review is not a proof of correctness. Reviewers can misunderstand code, overlook defects, or share the same incorrect assumptions as the author.

**2\. Maintaining code quality and maintainability**

Code doesn't just need to work today. Someone needs to understand and modify it six months from now.

Code review helps enforce shared expectations around\:

- Readability.
- Simplicity.
- Naming and structure.
- Separation of concerns.
- Architectural consistency.
- Avoiding unnecessary complexity.

This is particularly important in a team because code is a shared asset.

The underlying problem is\:

> How do we prevent a codebase from becoming a collection of individually reasonable decisions that collectively create an unmaintainable system?

**3\. Knowledge sharing and reducing knowledge silos**

This is an underrated reason for code review.

Imagine one engineer implements a payment system. Without code review, that engineer might become the only person who understands it.

Code review creates opportunities for\:

- Other engineers to understand unfamiliar components.
- Sharing domain knowledge.
- Learning implementation patterns.
- Understanding architectural decisions.
- Reducing dependency on individual engineers.

In this sense, code review is also a learning mechanism.

**4\. Establishing collective ownership and accountability**

Software is generally built by teams, but individual developers make implementation decisions.

Code review introduces a shared checkpoint.

It helps ensure that\:

- Changes are visible to the team.
- Important decisions aren't made in isolation.
- Someone other than the author has considered the consequences.
- The team has an opportunity to challenge risky decisions.

The underlying problem\:

> How can a team collectively own a system when individual engineers are responsible for implementing individual changes?

**5\. Managing organizational and technical risk**

This goes beyond whether the code is good.

A change might be perfectly readable and technically elegant but still introduce substantial risk.

For example\:

- A database migration could cause downtime.
- An API change could break downstream consumers.
- A permission change could expose sensitive data.
- A caching change could create stale data.
- A deployment change could make rollback impossible.

Code review provides an opportunity to evaluate the impact of a change in the context of the larger system.

# What problem is code review actually solving?

I would consolidate those five reasons into three fundamental objectives.

## 1\. Risk reduction

Catch mistakes, identify security issues, challenge assumptions, and prevent harmful changes from reaching production.

---

## 2\. Collective understanding

Ensure the team understands what is changing, why it is changing, and what consequences it might have.

---

## 3\. Long-term sustainability

Maintain a system that people can understand, operate, extend, and modify without accumulating excessive technical debt.

Notice something?

None of these objectives explicitly says\:

"Read every line of code."

Reading code is just one technique for achieving these objectives.

And this distinction becomes particularly important with AI.

# What should code review focus on in the AI era?

I would propose five areas.

| Focus | The question reviewers should ask |
|--------|--------|
| Intent | Does this change solve the right problem? |
| Correctness | Does it behave correctly, including edge cases? |
| Architecture | Does it fit the system's design and constraints? |
| Risk | What can go wrong in production? |
| Comprehensibility | Can the team understand and maintain this change? |

The last one is particularly interesting.

With AI, we may have a situation where code is technically correct but nobody understands why it works.

That creates a new kind of risk: **the team becomes dependent on code that it cannot confidently modify.**

I would argue that this deserves more attention, not less, in the AI era.

# Code review as a confidence-building process

Here's how I would reframe the whole thing.

# Modern code review

A layered approach to establishing confidence in a change.

**Automated and AI checks**

Style, static analysis, generated tests, obvious bugs, dependency and security checks.

---

**Behavioral verification**

Unit, integration, contract and end-to-end tests. Verify what the software actually does.

---

**Human judgment**

Intent, architectural decisions, business assumptions, trade-offs and operational risks.

---

**Collective ownership**

The team understands the change and is comfortable owning its consequences.

---

**Sufficient confidence to ship**

One subtle but important point: tests and AI reviews are evidence, not guarantees. Human review is also imperfect. The goal is to combine independent forms of evidence rather than pretend any single one can establish correctness.

# The last thing

Code review in the past is often about a lot of back and forth and take time. But nowadays, many times the task of fixing is being handed to another agent and resolve them automatically.

What this means: you should not restrict yourself to minimize the number of findings anymore because the capacity to fix comments have increased. But also, don't maximize the number of findings because it looks good.

We want code review to be a confidence-building process. Remember: the goal is to identify genuine problems, not to minimize or maximize the number of review comments.

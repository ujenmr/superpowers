---
name: requesting-code-review
description: Use when completing tasks, implementing major features, or before merging to verify work meets requirements
---

# Requesting Code Review

Dispatch a code reviewer subagent to catch issues before they reach your human partner. The reviewer gets precisely crafted context for evaluation — never your session's history.

**Core principle:** Review finished work against its requirements, with fresh eyes.

## When to Request Review

**On finished work, before merge.** This is the review that counts: it sees
the whole change against what was asked for.

**Mid-work, when later work builds on this piece** and a mistake here would
be expensive to unwind: an interface other tasks consume, a migration, a
security boundary. superpowers:subagent-driven-development's task review is
this case, and that skill says when it runs.

**When you want a fresh reader:** stuck, about to refactor, or just fixed a
complex bug.

A review after every small step re-reads code the final review reads again,
and pays for a fresh context each time.

## How to Request

**1. Get git SHAs:**
```bash
BASE_SHA=$(git merge-base origin/main HEAD)  # the commit the work started from
HEAD_SHA=$(git rev-parse HEAD)
```

**2. Dispatch code reviewer subagent:**

Dispatch a `general-purpose` subagent, filling the template at [code-reviewer.md](code-reviewer.md)

**Placeholders:**
- `{DESCRIPTION}` - Brief summary of what you built
- `{PLAN_OR_REQUIREMENTS}` - What it should do
- `{BASE_SHA}` - Starting commit
- `{HEAD_SHA}` - Ending commit

**3. Act on feedback:**
- Fix Critical issues immediately
- Fix Important issues before proceeding
- Note Minor issues for later
- Push back if reviewer is wrong (with reasoning)

## Example

```
[Just completed the last task: verification and repair for the index]

You: The work is finished. Let me request code review before merge.

BASE_SHA=$(git merge-base origin/main HEAD)
HEAD_SHA=$(git rev-parse HEAD)

[Dispatch code reviewer subagent]
  DESCRIPTION: Added verifyIndex() and repairIndex() with 4 issue types
  PLAN_OR_REQUIREMENTS: docs/superpowers/plans/deployment-plan.md
  BASE_SHA: a7981ec
  HEAD_SHA: 3df7661

[Subagent returns]:
  Strengths: Clean architecture, real tests
  Issues:
    Important: Missing progress indicators
    Minor: Magic number (100) for reporting interval
  Assessment: Ready to merge once Important is fixed

You: [Fix progress indicators]
[Continue to finishing the branch]
```

## Who Reviews

Dispatch a reviewer subagent when you wrote the code under review, or when
the diff is large enough to crowd the context you need to keep driving the
work. The author has the author's blind spots, and a dispatched review keeps
the diff and the evaluation in the reviewer's context: only the findings
come back to you.

Hand the reviewer precisely crafted context, never your session's history.
That keeps it on the work product, not your thought process.

## Red Flags

**Never:**
- Merge without a review of the finished work because "it's simple"
- Ignore Critical issues
- Proceed with unfixed Important issues
- Argue with valid technical feedback

**If reviewer wrong:**
- Push back with technical reasoning
- Show code/tests that prove it works
- Request clarification

See template at: [code-reviewer.md](code-reviewer.md)

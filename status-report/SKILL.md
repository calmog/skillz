---
name: status-report
description: >-
  Report where a session or run stands: one line per goal with a done/N count, then the
  decisions waiting on the user, each with one sentence of context and a recommendation.
  Use when the user asks "status", "where are we", "what's left", "what's waiting on me",
  "status for each goal", "give me a status update", or at the hand-back of a multi-goal run
  (orchestrator, overnight run, several tickets). NOT a progress ping while work is unblocked,
  and NOT a recap of how the work was done.
author: calmog
---

# Status report

The reader wants two things: how far each goal got, and what only they can unblock. Everything
else is cut.

## 1. Goals, with done/N

Start with one bold line: `**<done>/<N> goals done.**` A goal is done only when it meets its
real definition of done (merged, shipped, sent, answered), not when the code is written. If
none is done, say `0/N` plainly.

Then one line per goal, in the order the goals were set:

`<goal> · <k>/<steps> · <where it stands> · <next, and who>`

- `<steps>` is the goal's path to done, the same path for goals of the same kind, so the counts
  compare. Name the path once above the list, e.g. `built → tests green → pushed → PR → merged`.
- `<where it stands>` is the furthest step reached, plus a flag only if it changes what happens
  next (tests not re-run after a fix, a deploy precondition, a dependency on another goal).
- `<next, and who>` says whose move it is: `me: open PR`, `you: PR OK`, `<person>: reply`.
- Goals sharing the same state and next step collapse into one line (`A, B, C · 3/5 · ...`).

## 2. Decisions waiting on you

Only what the user must decide or approve. Each item is one bullet:

`**<decision as a question>?** <one sentence of context: why it matters, what it blocks>. I'd <recommendation>, because <reason>.`

- Every item carries a recommendation. "Your call" with no lean is not allowed; if the options
  are truly even, say which you'd pick and that the difference is small.
- Order by what blocks the most, or what has a deadline.
- A thing you can do or decide yourself is not a decision for the user. Do it, or list it as
  your next step in section 1.
- Questions for third parties go here only as "send this question to X?", with the draft ready.

## 3. Cut

- How you verified, which tools ran, steps that went fine.
- Items already listed in section 1 repeated in section 2.
- Waiting states that need nothing from the user (they stay in section 1 with the person named).
- Paragraphs. Every line stands alone.

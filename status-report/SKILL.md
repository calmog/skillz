---
name: status-report
description: >-
  Report where a session or run stands, in a fixed format: a headline count of goals fixed
  locally and how many still need merge, a goal table with status icons, a table of decisions
  waiting on the user (each with context and a researched recommendation), and the items the
  session re-checked and took off the user's list to settle itself. Use when the user asks "status", "where are we", "what's
  left", "what's waiting on me", "status for each goal", "give me a status update", or at the
  hand-back of a multi-goal run (orchestrator, overnight run, several tickets). NOT a progress
  ping while work is unblocked, and NOT a recap of how the work was done.
author: calmog
---

# Status report

The reader wants three things: how far each goal got, what only they can decide, and what was
decided for them. The format is fixed so every report reads the same. Do not add, rename or
reorder sections, columns or icons.

## Steps every goal goes through

`fixed locally → tests/CI green → PR → merged`, counted as `k/4`. **Fixed locally** means the
body of work is complete, before any tests or CI run. A goal that isn't code (a reply, a doc)
keeps the four steps and maps them as close as possible: drafted, checked, sent for approval,
done. These steps are never printed in the report.

## 1. Headline

One bold line: `**<X>/<Y> fixed locally · <Z> need merge**`. X counts every goal at step 1 or
further, merged ones included. Z is the number of those X that are not merged yet. If Z is 0,
end the line at `fixed locally`. If X is 0, write `0/Y` plainly.

## 2. Goal table

| | Goal | Progress | Where it stands | Next (who) |

- Icon column, one of exactly these five:
  - ✅ merged or done
  - 🔀 fixed locally, at any step before merge
  - 🚧 being built, not fixed locally yet
  - ⏳ pending, not started
  - 🛑 blocked on the user, and the row points to a decision in §3 (`you: decision 1`)
- **Goal**: 1-4 words, in the order the goals were set.
- **Progress**: `k/4`.
- **Where it stands**: the furthest step reached, plus a flag only if it changes what happens
  next (tests not re-run after a fix, a dependency on another goal).
- **Next (who)**: `me: <action>`, `you: <action>`, `<person>: <action>`, or `—` when done.
- Goals with the same state and next step share one row (`A, B, C`).
- **Only your own goals.** When this session is one of several (a team leader with worker
  sessions), a goal you handed to another session or the team leader is done on your side:
  ✅ with `—`. **Next (who)** never names another session or the team leader; they already know
  their own work. The one exception: your own goal is blocked on their work, written as
  `waiting: <session>, <what>`.

## 3. Decisions for you

| # | Decision | Context | Recommendation | Source |

Only technical or product decisions: a choice between options that changes what gets built or
how it behaves. A go-ahead for the next step (commit, push, open a PR, merge, deploy, file a
ticket) is never a decision row, even when a rule requires the user's OK for it; it goes in §2's
**Next (who)** as `you: OK <step>`, and that row's icon follows its state, not 🛑.

- **Decision**: bold, 1-3 words.
- **Context**: one short sentence a person can read without the code: what it blocks, the
  options and what each costs.
- **Recommendation**: the option you'd take, said plainly. Required on every row. If the
  options are truly even, pick one anyway and say the difference is small.
- **Source**: where the recommendation came from: `web: <site>`, `my-code-review`, or
  `context`. Before you write the row, get the recommendation from the cheapest source that
  settles it: your own context for a call that follows from the work, a web search for external
  facts (vendor limits, docs, best practice), and the `my-code-review` skill for code-design
  trade-offs.
- Order: what blocks the most first, then deadlines.
- A question for a third party goes in as "send this question to X?", with the draft ready.
- Nothing waiting → write `Nothing waiting on you.` under the heading, no table.

## 4. Taken off your list

| Decision | Context | Decided | Source |

This section exists to make you re-check what you're waiting on the user for. It is not a log
of calls you already made during the work; those are never listed.

Before you write §3, go through every item that was waiting on the user when the report was
asked for, and ask of each: can I settle this myself now? An item can come off the user's list
only if it is small (technical, low impact) **and** easy to reverse (a config value, a
regenerated file, a revertible commit). For each one that qualifies, get the answer from the
same sources as §3, act on it, and list it here. Everything else stays in §3, including small
items that are hard to reverse (a data migration, a message sent, a public release, a deleted
resource), so the user can approve them before you act.

Same column rules as §3. Close the section with one line: `Say so to reverse any.` If nothing
came off the list, leave the section out. Don't add rows to fill it.

## Cut

- How you verified, which tools ran, steps that went fine.
- "Unknown" or "not checked" on anything one lookup with a tool you have would settle (a
  ticket, a Todoist task, a file). Do the lookup before writing the report. If the item turns
  out done, it's not news: leave it out. Flag something as unknown only when no tool can
  answer it.
- A goal from §2 repeated in §3, except as the `you: decision N` pointer.
- Waiting states that need nothing from the user: they stay in §2, with the person named (someone
  outside the run, never another session or the team leader).
- Prose between the sections. Every line of the report sits in the headline or a table.

## Example

**5/8 fixed locally · 3 need merge**

| | Goal | Progress | Where it stands | Next (who) |
|---|---|---|---|---|
| ✅ | Login redirect loop | 4/4 | Merged | — |
| ✅ | CSV export encoding | 4/4 | Merged | — |
| 🔀 | Rate-limit retries, Dashboard empty state | 3/4 | PRs #212, #214 open, CI green | you: approve merge |
| 🔀 | Webhook signature check | 3/4 | PR #215 open, review comment fixed | you: approve merge |
| 🚧 | Invoice PDF layout | 0/4 | Layout half done | me: finish layout |
| ⏳ | Audit log export | 0/4 | Not started, after Invoice PDF | me: start next |
| 🛑 | SSO for client tenant | 0/4 | Blocked: no IdP metadata | you: decision 1 |

**Decisions for you**

| # | Decision | Context | Recommendation | Source |
|---|---|---|---|---|
| 1 | **SSO metadata** | The client hasn't sent IdP metadata, so SSO can't be built or tested; their IT took 5 days last time. | Send the drafted request today, build against a mock IdP meanwhile. | context |
| 2 | **Retry ceiling** | 5 retries can hold a request up to 30s, which looks like a hang; 3 caps it at 7s but drops more during outages. | 3 retries, plus a log line on the final failure. | web: provider docs, my-code-review |

**Taken off your list**

| Decision | Context | Decided | Source |
|---|---|---|---|
| **Snapshot update** | Was waiting on you to approve new snapshots; the 2 failures differ only in font rendering, not layout. | Regenerated them. | context |
| **Clock skew** | Was waiting on you to pick 10 or 5 min of allowed skew; the provider recommends 5. | Set to 5 min. | web: provider docs |

Say so to reverse any.

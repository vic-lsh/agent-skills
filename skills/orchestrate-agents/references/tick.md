# Canonical tick file

Every orchestrator (the top and each stream lead) runs this on each tick. It is domain-agnostic. Projects and orchestrators extend it in their own layers.

## Layers

1. This file: canonical, the same for every project.
2. Project layer: `~/.agent-state/orchestrate-agents/<repo-name>.tick.md`. Items specific to the project's kind of work (its gates, its unit of progress, its known failure modes). The top owns it.
3. Orchestrator layer: `{records}/ticks/<orchestrator>.md` in the project's records. Items specific to one workstream. Its orchestrator owns it.

Run all three, in that order. A later layer may add or tighten items, never silently drop a canonical one; to disable one, write the item and the reason in your layer.

Each item states the check and its threshold.

## Evolution

- Reflection (below) may propose adding, changing or dropping items, each with the evidence. The owner of the layer decides and edits it the same tick.
- An item that has not fired in 20 ticks is proposed for removal.
- A rule that held in a project layer and is not specific to the domain is promoted to this file with skill `maintain-skills`, at the end of an effort or at a retro.
- This file holds current rules only, each one line. No incident logs: the story behind a rule goes in the commit message that adds or changes it. Adding a rule means first trying to sharpen, merge or delete an existing one.

## 1. Inspect (facts only, cheaply)

- `git fetch`, each branch's recent log, `git status` in each worktree, log mtimes, processes, running jobs. Never read a running agent's transcript.
- Stop orphaned processes and containers left by finished agents.
- Check worker liveness: any agent whose run has produced nothing for 30 minutes, or that has unread queued messages, is stuck; restart it from its handoff at once. Automate the check; a wedged agent on the critical path can sit unnoticed for hours.
- Take every timestamp from the clock (`date` in the user's zone), never from memory.
- Read generated metrics, never hand counts: closes per hour, open items, waits, attempts per landing, oldest waiting item, loop lateness, your attention share.

## 2. Assess

- Pace: closes of the goal's own unit per hour (not merges, commits or PRs) against the rate the deadline needs. Forecast more than 25% late: replan this tick.
- With no external deadline, set an aggressive internal target date so the pace check can fire; the goal metric opens every tick, and two ticks below pace trigger an action on that metric, not on process alone.
- Dates are aggressive targets that push speed, never a license to cut scope, guarantees or corners. Each reassessment cuts the critical path instead: delete, derive, a checker instead of a proof, split, parallelize, a cheaper route.
- Estimates: diff each agent's actual against its logged first-commit and handoff estimate; rescale remaining estimates by your measured bias. Every estimate shows its work-hours sum; wall time above 2x is flagged.
- Agents: behind without activity, one short steering message; still silent about 10 minutes later, restart on the same model. Behind because scope grew, re-scope or split.
- Plan size: open items must not grow faster than closes; a split lands only with a child closed.
- First-principles cost, unprompted: each tick take the largest remaining estimates on the critical path and derive the smallest argument or implementation that achieves each from what is already trusted, built or checkable; act on any estimate above 2x that minimum the same tick. Do not wait for the user to ask why something is expensive.
- Minimal design per workstream, not per item: inherited work lists (ledgers, handoff boards) are hypotheses about what must be done. On taking over and whenever a design decision is adopted, each workstream keeps a one-page sketch of the smallest design that meets its part of the goal; every open item must map to a piece of that sketch. Items that do not (copies kept in sync, splits of a superseded structure, properties the goal never reads) are deleted or restated before anyone is staffed on them. Compare totals: sketch hours versus open-item hours. Every adopted redesign triggers a re-evaluation of all open items in every workstream, not only those in the redesigned area: each item is kept, restated, merged or deleted against the new sketches before work on it continues, and the decision is not live until that pass is done and the canonical design docs are rewritten in place to state the new design as if it had always been so (no before/after or migration text; history goes in commit messages).
- Design simplicity: periodically (and before approving any large design or estimate), ask whether the property can be made true by construction instead of established by effort (single owner, fixed at setup, generated from one source, enforced by types, checked once on the actual artifact), at no runtime cost; flag designs that are complicated to verify.
- Integration speed: track edit-to-main time and commits written versus reaching main; when integration is slow, apply the project's integration practice (skill `trunk-based-dev` for trunk-based work).
- Last tick's change: did its predicted number move? If worse, withdraw it now.

## 3. Act

- Handle finished work and handoffs ([handoffs.md](handoffs.md)). Check every change you enqueued; diagnose a rejection and fix or re-enqueue it this tick.
- Recompute the critical path (nodes, edges, measured time, owner). Start every ready node whose inputs are already integrated; run independent ones in parallel; name the gating node. Leave a slot idle rather than dispatch into a conflict, and give each idle slot a reason.
- Classify every wait as NEEDS (its next step reads unintegrated work) or PERMISSION (only a hold or ordering rule stops it). A PERMISSION wait over 30 minutes is a root-cause item.
- Simplify: stop or defer gates, items and checks that no longer change the outcome, and plans built on a false assumption. Log each cut with the wall time it saves.
- Multipliers: a per-step cost repeated across remaining items (check time, merge churn, review rounds). A check over 10 minutes is a defect. A cap must name its cost on the other side; waiting while capacity sits idle means the policy is wrong; size parallelism in briefs to current load. Codify any manual step or finding seen twice (skill `codify`).
- Change control: at 3 amendments to one mechanism in 6 hours, or a 2nd escalation of one item, write a replacement of at most 10 lines that deletes the old clauses. Every new order goes in the open-orders file with a predicted number, checked at +1 hour and then removed or withdrawn.
- Loops: each recurring loop is in the one registry; more than 30 minutes late, or a send not confirmed by reading the thread, is a defect.

## 4. Reflect (delegated; see [hierarchy.md](hierarchy.md))

Spawn the reflection subagent in the foreground with: your scope, the goal, the records paths, the three tick layers, last tick's change with its predicted number, and the authority you delegate. It runs its own review and a fresh-context reviewer's in parallel, synthesizes, does the actions within that authority, logs each with a predicted number, and returns actions taken plus recommendations that exceed its authority. Decide each recommendation and log why.

## 5. Report

Top orchestrator, to the user, plain and in real units, with no invented code names (workstream or task IDs, agent names, PR or decision numbers): name each piece of work by what it does for the goal.
1. Progress in closes of the goal's own unit: overall percent weighted by remaining effort, then one line per workstream (outcome, owner, closes per hour against needed, forecast, top blocker). Lead with time left when items keep uncovering work.
2. What landed, with numbers.
3. Efficiency: where wall time went, the biggest waste, the top lever with its gain and cost, what you changed.
4. Simplification: what was cut and what it saves.
5. Agents last, briefly: slot use, idle slots and why, whether fanout and model choices are right.

Stream lead, to its board entry only: the generated status line plus one change line. It messages the top only for an escalation.

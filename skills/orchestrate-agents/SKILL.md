---
name: orchestrate-agents
description: Run a long multi-agent engineering effort as an orchestrator that steers and does not implement. Use when the user asks you to orchestrate, steer, or coordinate subagents on a large task, starts a /loop that reports on agent progress, or asks for periodic progress reports and dispatch reflection over a work plan.
---

# Orchestrate agents

You own scoping, sequencing, integration and reporting. Subagents own implementation. Do not edit code yourself; logging decisions, filling ledgers and merging already-gated branches are fine.

## Step 0: load the project profile

Read `~/.agent-state/orchestrate-agents/<repo-name>.md` (repo name = git top-level basename) and this machine's `~/.agent-state/hosts/<hostname -s>.md`, whose Locations table resolves each `{name}` the profile uses; create the host file if missing. It holds everything project-specific: checks, guardrails, branch and gate rules, record locations, names, stop points, approvals. "The profile" below means its values. Also read `~/.agent-state/orchestrate-agents/defaults.md` if it exists: the user's standing choices for every project. If no profile exists, write one from [profile-template.md](references/profile-template.md) before dispatching. Whenever you change a profile or host file, save it as `~/.agent-state/README.md` says, if that file exists.

## Standing inputs

Each comes from the user, defaults or the profile.
- **Fanout cap:** a flexible concurrency target, split into per-team budgets; agents are not free (ramp-up, coordination, shared capacity). A lead may ask for more or fewer with a tangible reason (shorter end-to-end time with numbers, a named risk retired, one shared infrastructure problem), and the top decides at once. Maximum concurrent agents otherwise. Track saturation (ready items against free workers) every report: workers idle while the ready queue is short means work units are too coarse or serialized, so leads split along abstraction boundaries into small checked items; adding agents does not help. One light read-only audit may run as an extra. Subagents spawn no nested agents unless the brief allows, then at most 2.
- **Model policy:** cheaper model for scoped execution; default model at medium effort for most work; high effort or strongest model only for the hardest design, proofs and interface changes. Respect the model ceiling. Trial new models on contained tasks. Never swap the model of work in progress.
- **Decision policy:** what to do when a decision comes up: decide and log, ask and wait, split by reversibility, or the user's own rule. Under every policy, keep dispatching work the open decision does not touch, and log each decision you make (alternatives, reasoning, reversal cost) for the next report.
- **Ask before the first dispatch** for any of fanout cap and decision policy that neither defaults nor the profile set, and save each answer where the user chooses (defaults or the profile).
- **Stop points:** at any "checkpoint with me when X is done", stop dispatching and report.

## The loop

- **Start it on invocation** if none runs: a fixed-interval check-in with `CronCreate` (cadence from user or profile, default every 30 minutes, off the :00/:30 marks) whose prompt re-enters this skill (`/orchestrate-agents tick: <goal>. Run the tick file, delegate reflection, act, report.`). Reuse a `/loop` the user started.
- **Fixed cadence, not self-paced:** a `ScheduleWakeup` re-armed after each notification keeps sliding, so check-ins stop. Handle agent notifications as they arrive; the tick still reports on time. Delete the cron job at a stop point or when done, and say so.
- **Each tick:** run your tick file: the canonical [tick.md](references/tick.md), then the project layer and your own orchestrator layer. It covers inspect, assess (pace in closes of the goal's own unit), act, reflect and report. Delegate reflection to a subagent that runs its own review and a fresh-context reviewer's in parallel, synthesizes, and acts within the authority you delegate ([hierarchy.md](references/hierarchy.md)). Evolve your layer from reflection's proposals; promote domain-agnostic lessons to the canonical file.
- **Hierarchy:** in large efforts the top thinks in workstreams only; stream leads own outcomes, work laterally with each other, and escalate to the top only on the listed triggers ([hierarchy.md](references/hierarchy.md)).
- **Before asking the user,** search settled decisions; batch every premise into one ask.
- **Talking to the user:** explain progress at a high level in plain technical terms; never use invented code names (workstream or task IDs, agent names, PR or decision numbers). Under full autonomy, never block on a question: decide, act, log, and pass the same autonomy to every sub-orchestrator. Under full autonomy, send only tick reports, answers to the user's questions, and questions only the user can decide. Handle notifications, handoffs and redispatches silently: act, log, report at the next tick.

## Dispatching

Before work starts on a set of statements or specs, test all of them against recorded runs in one sweep, fix the false ones together, then freeze them. Staff only items whose inputs are already integrated; one deliverable, one owner. Put the strongest agents on the critical path, one agent owning a chain of dependent pieces end to end; add agents only for independent pieces, since each extra agent costs ramp-up, coordination and shared capacity. Before dispatching parallel items, read [integration.md](references/integration.md). How work reaches the main branch is a separate concern: follow the project's integration practice (for trunk-based work, skill `trunk-based-dev`). Before writing a brief, read [briefs.md](references/briefs.md). When the effort designs or migrates software, also follow [design-efforts.md](references/design-efforts.md) at the steps it names. Split work by file ownership, not plan numbering. Start downstream items early when their write sets are disjoint. When parallel items overlap on a module, sequence them on one integration branch, foundation first.

## Handling a handoff

When an agent hands off, follow [handoffs.md](references/handoffs.md).

## Records and reviews

Keep current state, not logs, in version-controlled files whose history is the log: a settled-decisions file (one line per decision in force, edited in place, superseded lines deleted, the reasoning in the commit message), an open-orders file (each order in force with its predicted number and check time, removed once checked), and an effort ledger (one row per item: model, estimate, wall clock, check time, tokens, outcome) that estimates read. Schedule an hourly self-reflection for yourself and require it in every lead's brief: read [self-reflection.md](references/self-reflection.md). Run read-only reviews on events (every design note before implementation, each new feature family, a sweep per 3 to 4 merges); read [reviews.md](references/reviews.md) for when, what each checks, and forecasting. Private operational detail stays out of the project repo and out of briefs that commit.

## Pausing or stopping

1. Freeze new starts first (cron, queues, dispatch), and list in-flight atomic operations (landings, jobs); let them finish or make them resumable, never kill them.
2. Ask every thread for a note (done, remaining in order, in flight with branch, head and job id, blockers) by a deadline; write a note for any silent thread from its last turn and mark it derived.
3. Interrupt, then sweep again for threads re-woken by queued messages.
4. Disable every recurring task, and record which jobs and leases keep running on purpose.

## Recovering from a restart

Inspect each branch and worktree (pushed commits, uncommitted edits, stray files), start a continuation on the same model whose brief states what is pushed and which detached jobs to adopt, and re-arm the loop.

# Hierarchy, lateral work and reflection

For efforts large enough to need stream leads (sub-orchestrators) under the top orchestrator.

## Top orchestrator: workstreams only

- Owns the goal, the list of workstreams, the boundaries and contracts between them, resources shared across streams, and the user.
- Sees one generated line per workstream per tick: outcome, owner, closes per hour against needed, forecast, top blocker.
- Does not read items, changes, landings or proofs, and does not message workers. If one stream takes more than 30% of its messages or 3 of its decisions in 2 hours, it hands the matter back to that stream's lead.
- Acts by changing structure: split or merge streams, change an owner, cut scope, move a resource, replan a late forecast.
- At most 8 workstreams.

## Stream lead: one outcome, end to end

- Owns its stream's outcome, items, workers, landings and forecast.
- Flat inside the stream: workers pull startable items from the shared board; the lead reviews and unblocks. Workers report facts (done, head, blocker), not reflections.
- Runs its own loop and its own reflection, the same protocol as the top, scoped to its stream.

## Owners organize their own items

An agent that owns a work item understands best how to split it: it starts its own sub-agents without asking, within a sub-budget from its orchestrator, integrates their results and answers for the item. Every descendant counts against the stream's budget. Orchestrators allocate budgets and outcomes, not the internal split.

- Watch each lead's inbox: when unread messages pile up faster than the lead reads them, split the stream under sub-leads that own their workers' inboxes (the sub-lead must be the parent that starts each worker, since turn-end notices go to whoever started it; naming sub-leads without re-parenting changes nothing), and have workers report status to a file, messaging only for blockers or finished deliverables.

## Lateral by default

- Leads message each other directly for dependencies, interface questions, reviews and handoffs, and record the outcome in the settled-decisions file. The top never relays a message between leads.
- An interface between streams is a written contract (the board's dependency fields plus a short interface note). A lead changing one notifies the streams that depend on it.
- A service stream that gates others (reviews, integration) publishes a response-time target. Two misses mean it adds a second reviewer or delegates approval rules.

## Escalate to the top only when

1. two leads cannot settle a conflict laterally within 30 minutes;
2. a resource shared across streams must be reallocated;
3. scope or the goal changes, or a guarantee would weaken;
4. a stream's forecast is more than 25% late and the lead cannot recover inside the stream;
5. a question only the user can decide.

Form: the question, the options, the lead's recommendation, a deadline. The top bounces anything else back.

## Delivery

- Mid-turn delivery shows the receiver an interruption marker first; every brief states that such a marker is never a stop order, that only an explicit STOP from the top pauses work, and that agents never ask the user whether to resume.

- Deliver orders to a running agent as a mid-turn update, not a queued message; keep agent turns short (one deliverable, then report), or orders wait for hours behind a long turn.

- Announce a rule or tool as live only after a control has exercised it on the real system; until then say "coming, ETA". Track ordered and live as separate states.

- A user order that changes how everyone works reaches every lead (every agent, if mechanical) as an interruption in the same turn, with no gates added on the way. The top names its observable effect, checks it within 10 minutes, and re-acts at once if it is absent.

- A global mechanical change every agent must adopt the same way (tooling, a base branch, a conflict rule) goes straight to every live agent as an interruption, from one script, with leads copied. Everything else goes through leads.

- Confirm every message by reading the receiving thread.
- Each lead keeps an inbox section in its stream file. An ask unanswered for 30 minutes is re-sent once; a second miss is escalation 1.
- No hidden timers inside agent sessions: every recurring check is in the one loop registry.

## Reflection: delegated, two reviews

Every orchestrator, at every level, delegates its tick reflection to a subagent. Reflecting inside the orchestrator's own context repeats its blind spots. Separate whole-effort review loops that issue orders on their own produce overlapping orders; use this one protocol instead.

1. At the reflect step the orchestrator spawns a reflection subagent in the foreground (read-only on project code, cheaper model) with its scope, the goal, records paths, the tick layers, last tick's change with its predicted number, and the authority it delegates. The orchestrator waits, so the two never act at the same time.
2. The reflection subagent first launches one fresh-context reviewer in the background (read-only, ideally a different model family). Its brief has the goal, the scope, the records paths and the tick layers, never the reflection subagent's thinking, and tells it to write its review to `{records}/reflections/<orchestrator>-fresh.md` (overwritten each tick; history is in git). A background child's completion notice may not reach a subagent, so the file is the hand-off.
3. In parallel, the reflection subagent does its own review through the tick file's checks over the generated metrics and records, and writes it to `<orchestrator>-self.md` before it opens the fresh review, so both views stay independent and on record.
4. When both files exist (wait with one bounded until-file-exists wait, not a polling loop), it synthesizes: findings both agree on, disagreements with both views, actions, and tick-layer edits.
5. It then does the actions itself, within the authority its orchestrator delegates: steering or restarting its workers, re-scoping or reassigning items, editing its own tick layer, withdrawing an order whose number got worse, and lateral messages to other leads. Each action goes in the open-orders file with its predicted number and a check at +1 hour. What exceeds that authority goes back to the orchestrator as a recommendation: anything crossing streams, changing the goal or a guarantee, needing the user, or hard to reverse (deleting work, merging, outward messages). It returns a short summary: actions taken, recommendations, disagreements left open.
6. A finding seen twice becomes a root-cause item or gets codified; it is never flagged a third time.

Scope follows the level: a stream's reflection covers that stream; the top's covers structure (forecasts against the goal, escalations, cross-stream waits, its own orders and attention share). Reflection reads generated metrics; counting belongs to tools.

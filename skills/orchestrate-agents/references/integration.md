# Integration, batches and expensive runs

## Dividing work

- **Two agents share a module only with a written ownership split,** and only for real critical-path time saved. The later one merges the earlier one's branch as it advances. Move ownership explicitly when routing a fix into someone else's file, and tell both agents.
- **Coupled changes go on one integration branch.** Before dispatching parallel PRs, list each one's write set. Overlap on a module means one integration branch with stacked, separately reviewable commits, the change that alters a shared assumption first. Disjoint PRs stay independent and land as soon as they are green; one big PR for everything is not the answer.
- **Split a shared file by responsibility rather than serialize on it.** A short mechanical split item (one concern per file) usually costs less than the wait. Design notes name each new item's file; briefs put new concerns in new files.
- **Shared registries:** per-item files and derived tables instead of one hand-edited list.

## Post-push safety at scale

- Cheap checks before push, the full suite after; developers start from the last known good commit.
- Verify the newest main per batch; on red, bisect in parallel and revert the culprit at once (the author re-lands it fixed).
- Close the tree when main stays red past a set time: only reverts and fixes land until green.
- Re-run a red check once before bisecting; track and quarantine flaky checks, since one flake misleads every bisect.
- Publish share of time red, time to culprit, revert rate and flake count.

## Conflict-resilient code

Aim for the minimum in principle: only two changes to the same logic conflict. Measure conflicts per file over recent commits, and fix the top files, not the merges.
- Do not commit generated files (tables, pins, baselines, counts); generate them at build or check time, or commit only their inputs.
- No hand-kept counters or totals; derive them.
- Registries of independent items become one file per item (or a directory scan, or a registration macro), not one shared list or a central enum and match.
- Lists that must stay shared: one item per line, sorted by a stable key, trailing separators, so independent additions touch different lines.
- Key derived records by the item itself (its span or name), not by a whole file or line numbers.
- Pin formatter and tool versions so no change reformats unrelated code.
- Split files by responsibility so independent work lands in different files.

## Batches and merges

- Critical-path items base on their input branches directly, not on the integration branch.
- Fold coupled changes that touch the same hot files (generated code, manifests) into one PR with separate commits; land file moves alone and fast; enqueue the moment checks are green.
- After any parent of a stack lands, sync the remaining PRs with main before enqueueing them.
- Each tick, list every open PR into the integration branch and reconcile it with the ledger; a READY marker without a completion notice still counts.
- Give large changes a deterministic landing path (a reserved window) so they cannot lose every race against smaller ones; track attempts per landing and the oldest waiting change.
- Batch finished branches. Start a batch merge when a slot is free and the critical path is blocked anyway, not after everything finishes.
- Pipeline: a merge agent runs host CI on a batch branch; a gate agent runs expensive or hardware gates; you merge into the integration branch from a temporary worktree and never touch another agent's checkout.
- When the integration head fails a check, fix it once there as one small item and tell running agents to merge that fix, instead of each fixing it on its own base.
- Trial merges: when merge-only failures (each side passes, the merged tree fails) occur more than about once per 6 to 8 batches, run an hourly trial merge of all in-flight branches with targeted checks. Below that rate it costs more than it saves. Track the rate in the ledger.

## Live and hardware runs

- Keep a live run going whenever resources and a slot allow; live runs find the bugs host tests miss. Build each from the main branch plus the reviewed fix branches it needs, with hashes recorded. Never wait for those fixes to clear a merge queue. Skip a run only when a known bug would crash it within minutes and no fix branch exists.
- For every bug a live run finds, ask which host test should have caught it and add that class of test.
- When a device or hardware path merges, run a hardware smoke test of it at once. Host tests run every pass the device path runs, or name the ones they skip. Build diagnostics (refusal causes, data dumps, stage-wise comparison with a reference) before the first hardware run.
- When hardware failures repeat, hold one hardware lease for one interactive debug agent instead of one gate run per fix.
- Check free disk space before parallel runs, and prune finished items' build state at acceptance.
- Before a run starts, and before claiming what it tests, check that its commit contains each feature's merge (`git merge-base --is-ancestor`) and that the feature is on in the served configuration; name both in the run's notes. A run not yet in its expensive phase moves to the newest commit when a feature it should test lands.
- To hit a noisy metric, set a fixed target below the limit and measure the maximum over several seeds; park after two chunks.

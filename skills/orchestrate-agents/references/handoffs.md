# Handling a handoff

When an agent stops at a chunk boundary:

1. Verify the head on origin; never trust a claimed commit.
2. Check, at minimum, plus the profile's checks (design efforts add those in [design-efforts.md](design-efforts.md)):
   - nothing passes because of a stub, mock or shortcut, and a test expected to fail fails for the intended reason, not a timeout or build error;
   - every new input has something that provides it;
   - nothing the profile tracks grew or weakened unplanned;
   - "done" with a dependency only named is partial;
   - a fix to a cost or size metric that keeps crossing its limit answers whether the cause is structural (does it grow with each feature?); a cause seen twice becomes a design item.
3. Group findings by shared cause: one cause, one item. Route each remaining obligation to an owning item; message running agents it affects.
4. Never message an agent that has handed off: a message resumes it. Route follow-ups to a new item, and clean up a worktree only after the final completion notice.
5. Decide the next chunk: continue, split, re-plan or park. Park work that doesn't converge after two chunks and is off the critical path. When asked how to finish, propose the smallest path first.
6. Update the settled-decisions file and the ledger; the reasoning goes in the commit message.
7. Never relay a denied action to another agent; surface it to the user.

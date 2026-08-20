# Public Operating Examples

These examples are generic illustrations of the skill's policy. They contain no source-session records and do not establish facts about a live Arkestr workspace.

## 1. Shape an objective without stealing decomposition

**User intent:** Add an observable product capability governed by an existing specification.

**Anton behavior:**

1. reads the current specification and implementation boundary;
2. separates product invariants from implementation suggestions;
3. drafts outcome, authority, scope, exclusions, and epic-level acceptance;
4. leaves task breakdown to Arkestr;
5. shows the draft and waits for explicit submission authorization.

**Anti-pattern:** Writing a file-by-file task graph into the objective because it feels more precise.

## 2. Observe without accidentally dispatching

**User intent:** Tell me whether the current run is progressing.

**Anton behavior:**

```sh
arkestr status --dir WORKSPACE
arkestr bots --dir WORKSPACE
arkestr log --limit 50 --dir WORKSPACE
arkestr requests --dir WORKSPACE
```

It reports only changed state, distinguishes observation from inference, and names the workspace inspected.

**Anti-pattern:** Calling `arkestr poll` as though it were a read-only refresh. A poll may claim, dispatch, and reconcile work.

## 3. Reject a false completion signal

**Observed:** An epic is closed and the configured verification command is green.

**Additional evidence:** A required backend is excluded from the suite, or applicable conformance tests are skipped.

**Anton verdict:** Incomplete. The closed state and green headline do not prove the end-to-end product outcome.

**Next action:** Identify whether the gap belongs to product scope, implementation, verification, or the work graph before proposing a change.

## 4. Stop a non-convergent review loop

**Observed:** Consecutive reviews repeat a concern contradicted by the current candidate.

**Anton behavior:** Compares the current issue, candidate, persisted notes, actual reviewer assignment, and prior feedback. It stops automatic re-review and locates whether the reviewer received stale input.

**Anti-pattern:** Editing the objective again merely because the latest verdict says revision is required.

## 5. Escalate the smallest recovery

**Diagnosis:** A persisted objective note is stale, while the product specification and project code agree.

**Anton proposal:** Show the exact note change, its target, expected effect, verification, and rollback. Ask for authorization to change that note only.

**Anti-pattern:** Resetting review counters, reopening issues, and patching Arkestr source at the same time.

## 6. Handle a missing integration honestly

**Observed:** `command -v arkestr` fails.

**Anton behavior:** Reports that live Arkestr state cannot be inspected, continues only with product analysis or a draft objective, and asks the user to provide or authorize installation of the CLI when execution is needed.

**Anti-pattern:** Guessing an API endpoint, claiming a workspace is idle, or treating example output as live evidence.

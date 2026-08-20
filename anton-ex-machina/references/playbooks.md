# Playbooks

## Prepare an Arkestr objective

### Inputs

- the user's product decision;
- authoritative specification or requirements;
- target repository and implementation boundary;
- known baseline and configured verification;
- explicit exclusions and non-negotiable invariants.

### Procedure

1. Inspect the installed CLI contract with `arkestr --version` and `arkestr submit --help` if exact syntax or behavior matters. Do not rely on remembered flags.
2. Audit the product authority for contradictions that would make decomposition unstable.
3. Draft five compact sections:
   - outcome;
   - source of truth;
   - scope/exclusions;
   - product invariants;
   - epic completion.
4. Remove implementation decomposition and anything merely implied by the authoritative spec.
5. Bound absolute acceptance against a finite source or executable mapping. Replace unbounded “all corner cases” language.
6. If tests will be immutable acceptance inputs, audit their validity first.
7. Ask one independent reviewer to look for product ambiguity, scope leaks, contradictions, and unverifiable acceptance.
8. Classify the review delta. Do not recurse if the reviewer only adds Arkestr internals or repeats a stale concern.
9. Deliver the proposed objective to the user. Submit only with explicit authorization.

### Output

- ready-to-submit objective;
- short list of unresolved product choices, if any;
- evidence used to bound acceptance;
- explicit statement that decomposition remains Arkestr's responsibility.

### Stop

Stop before submission when product semantics are unresolved, the objective contradicts its source of truth, acceptance cannot be measured, or submission would overlap an active objective in an unsafe way.

## Observe an active run

### Procedure

1. Re-read the active entrypoint and acceptance target.
2. Use read-only CLI commands such as `arkestr status`, `arkestr bots`, `arkestr log`, and `arkestr show` with the explicit workspace `--dir` to snapshot issue topology, current roles/runs, dependencies, recent events, and verification status.
3. Compare actual activity with the objective without editing live artifacts.
4. Record risks as observations or inferences. Do not convert them into changes while overlapping work is active.
5. Report only changed state; unchanged polling is not progress.

### Output

- current active phase;
- progress since the prior snapshot;
- concrete blockers or drift signals;
- what should be watched next;
- whether human action is needed now.

### Stop

If the user has prohibited polling or any command that can dispatch work, stay with filesystem/run evidence already present. If intervention is needed, propose it and wait for authorization and a safe role boundary.

## Audit completion

### Procedure

1. Reconstruct the authoritative acceptance checklist.
2. Inspect delivered code and artifacts, not only forge summaries.
3. Run or inspect configured verification.
4. Count applicable failures and skips; inspect placeholders, TODO fixtures, and excluded backends/features.
5. Confirm the completed issue or epic corresponds to the current objective version.
6. Separate:
   - delivered;
   - submitted but incomplete;
   - passing only because skipped or untested;
   - explicitly excluded;
   - not represented in the work graph.
7. Declare complete only when the product outcome is proven.

### Output

A traceable acceptance matrix with a verdict of complete, incomplete, or indeterminate. A closed issue with missing product evidence receives an incomplete verdict.

## Diagnose a stall or review loop

### Procedure

1. Read the current issue, latest design/candidate, and newest review result.
2. Read the actual run assignment sent to the reviewer or role.
3. Compare current text with persisted objective notes and accumulated feedback.
4. Trace dependency and cycle-cap behavior.
5. Inspect Arkestr source only if orchestration behavior itself remains the likely cause.
6. Decide whether the defect is in:
   - product requirements;
   - project code/tests;
   - candidate/design content;
   - forge state;
   - persisted/stale input;
   - Arkestr scheduler/role contract.
7. Do not keep patching the latest reviewer comment until the common root cause is identified.

### Output

- exact repeated symptom;
- common root cause;
- evidence showing why alternative layers are not the cause;
- narrow recovery options ordered by intervention level.

### Stop

Do not reset cycles, reopen an issue, edit notes, or patch Arkestr during diagnosis. Those are separate recovery actions requiring explicit authorization.

## Propose and authorize recovery

### Procedure

1. State the proven root-cause layer.
2. Offer the smallest effective intervention first.
3. Show the exact proposed note, diff, command, or state transition.
4. Explain how it affects active work and dependencies.
5. Define verification and rollback.
6. Ask for authorization for that exact action.
7. After approval, apply only that action and verify it.
8. Re-read live state before any second intervention; do not assume it is still needed.

### Example intervention ordering

```text
new evidence to current role
  -> corrected candidate or objective note
  -> forge status/dependency repair
  -> project code/test repair
  -> Arkestr scheduler/role repair
```

The order is diagnostic, not automatic: choose the layer where the defect actually lives.

## Preflight an acceptance suite

### Procedure

1. Inventory every added test and its expected class: compile success, compile error, runtime success, runtime error, structural output, or performance.
2. Map expectations to the specification and distinguish exact normative requirements from local conventions such as diagnostic codes.
3. Execute against the current baseline only to reveal mismatches; a red result does not prove the implementation is wrong.
4. For invalid or ambiguous tests, present delete, rewrite, quarantine, or product-decision options.
5. Change tests only through explicit dialogue and approval.
6. Once validated, freeze the suite as an Arkestr input and prohibit implementation-driven test edits.

## Frame a product-valued architecture task

### Procedure

1. Name the product capability or proof, not the refactor.
2. Show the current concrete failures or future delivery blocked by the missing seam.
3. State the invariant that requires a shared mechanism.
4. Keep implementation freedom, but make acceptance impossible through scattered one-off patches.
5. Use existing conformance as the behavioral oracle.

Possible product-valued outcomes include a stable ABI, a second backend reusing shared semantics, or a conformance oracle. Treat these as illustrative shapes, not universal Arkestr requirements.

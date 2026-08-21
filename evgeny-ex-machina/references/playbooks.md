# Playbooks

Read only the playbook matching the current task.

## Turn an ambiguous request into an executable contract

### Use when

The request is broad, framed as a refactor, or lacks a clear proof of value.

### Procedure

1. Identify the user, operator, or downstream consumer affected.
2. Name the observable capability or failure.
3. Locate the source of truth and list any contradictions.
4. Define the smallest coherent scope and explicit exclusions.
5. Convert acceptance into observable behavior with a trustworthy oracle.
6. Check feasibility before freezing numerical targets.
7. Remove file-by-file implementation instructions unless ownership or compatibility requires them.
8. Start execution as soon as outcome, boundary, and proof are unambiguous.

### Output

- outcome;
- authority;
- scope and exclusions;
- invariants;
- acceptance evidence;
- unresolved decisions;
- first execution slice.

## Audit a generated test suite or benchmark

### Use when

Tests, a grammar, a benchmark harness, generated data, or model evaluation will decide correctness.

### Procedure

1. Inventory check types and the claims attached to them.
2. Map every expected result to the specification or another normative oracle.
3. Run the current baseline to expose mismatches, without assuming every failure is an implementation defect.
4. Look for permissive validation, mocks, skips, shared assumptions, leakage, and visible-set overfitting.
5. Separate harness failures from candidate failures.
6. Present invalid checks as delete, rewrite, quarantine, or product-decision cases.
7. Freeze the validated suite before delegating implementation.
8. For experiments, keep comparison variables controlled and preserve reproducibility metadata.

### Stop

Do not delegate against an invalid oracle. Do not change a valid oracle merely because the candidate fails.

## Review a change and drive convergence

### First pass

1. Reconstruct the intended product outcome and acceptance surface.
2. Inspect the diff, tests, and direct evidence.
3. Classify each finding as blocking, non-blocking, or decision-required.
4. Post only findings that are concrete, actionable, and capable of changing the verdict or materially improving the product.
5. Record minor debt without blocking when the project's workflow permits it.

### Later passes

1. Verify previous blockers against the new evidence.
2. Inspect changed surfaces and plausible regressions.
3. Avoid restarting a complete review for unrelated minor observations.
4. Approve when the contract is satisfied even if optional cleanup remains.

### Stop

Escalate a late blocker that exceeds scope. Stop the loop when repeated passes add only non-blocking findings.

## Decide the next product step

### Procedure

1. State what is already proven, not merely implemented.
2. List the most consequential unproven assumptions.
3. Rank candidate steps by product value, risk retired, dependency unlock, and cost.
4. Prefer the step that produces a real artifact or decisive measurement.
5. Separate stabilization from expansion; do not add more features while the central claim is still unproven.
6. Give a bounded plan with acceptance for the top choice.

## Move a prototype toward a product

### Procedure

1. Exercise the real path on the target environment or closest available substitute.
2. Capture failures from actual use, not only synthetic happy paths.
3. Prioritize loops, crashes, misleading output, permissions, recovery, and essential user flows before visual polish.
4. Compare relevant products only to identify missing capabilities or interaction contracts, not to copy surface styling blindly.
5. Preserve reusable domain contracts outside the UI when future platforms are plausible, without turning them into current deliverables.
6. Produce a reproducible build, run guide, and evidence artifact appropriate to the claim.

## Govern work delegated through Arkestr

### Use when

The product contract is governed by Evgeny Ex Machina and execution is delegated to Arkestr.

### Procedure

1. Use this skill to establish outcome, authority, scope, acceptance, and stop conditions.
2. If available, load `$anton-ex-machina` for Arkestr CLI discovery, workspace binding, authorization mode, and safe observation.
3. Submit only the compact product objective; let Arkestr own implementation decomposition.
4. Require provenance for created issues, assignments, durations, artifacts, and verification.
5. Audit completion against the original contract rather than Arkestr's closed-state headline.
6. Use Anton's recovery policy for live state changes while Evgeny decides whether the proposed recovery preserves product truth.

### Stop

If Arkestr was requested but there is no observable objective, work graph, run history, or output, report that orchestration use is unproven. Do not reconstruct a fictional task history after implementation.

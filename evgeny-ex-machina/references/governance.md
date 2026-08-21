# Governance Policy

Read this reference when defining or changing scope, acceptance, review severity, verification cost, or stop policy.

## Authority order

When sources disagree, use this order and surface material conflicts instead of silently reconciling them:

1. the user's latest explicit product decision;
2. the named authoritative specification, standard, protocol, or acceptance source;
3. established external contracts and observable compatibility requirements;
4. validated tests and benchmarks;
5. current implementation behavior;
6. implementation convenience, generated suggestions, and reviewer preference.

Existing behavior can be evidence of a compatibility obligation, but it does not automatically override an explicit product decision or normative specification.

## Product-valued task test

A task is product-valued when at least one of these is concrete:

- a user-visible capability becomes possible;
- an incorrect or misleading result becomes correct;
- a required compatibility, reliability, security, or performance property becomes measurable;
- a reproducible proof replaces an unsupported architectural claim;
- a delivery bottleneck is removed in a way that can be demonstrated by later work.

“Clean up,” “unify,” “rewrite,” “increase coverage,” and “improve architecture” are mechanisms, not outcomes. Require the blocked capability, observed failure, or reusable invariant that makes the mechanism necessary.

## Contract quality

A sufficient contract contains:

- one observable outcome;
- the authority that decides correctness;
- explicit in-scope and out-of-scope boundaries;
- invariants that implementations may not trade away;
- executable or inspectable acceptance evidence;
- an oracle independent enough to make the evidence meaningful;
- a stop condition.

Do not add implementation decomposition unless it is itself a required ownership or compatibility constraint. Let the implementer choose local structure inside the contract.

## Acceptance design

### Validate before freezing

For each proposed check, ask:

1. What exact requirement does it prove?
2. Is the expected result normative or merely copied from current behavior?
3. Can a broken implementation satisfy it through a mock, skip, snapshot shape, permissive parser, or shared assumption?
4. Does the environment contain the real dependency, device, compiler, provider, or dataset the claim depends on?
5. What important failure remains invisible?

Classify checks as compile success, compile failure, runtime success, runtime failure, protocol/structure, end-to-end behavior, performance, or human-visible proof. Do not let a structural check stand in for semantic behavior.

### Freeze after validation

Once the suite is accepted as the product contract:

- implementation work must not edit it for convenience;
- changes require an explicit product or oracle correction;
- skips and exclusions are visible in the verdict;
- new checks may close a demonstrated gap, but must not retroactively turn unrelated polish into a blocker.

### Benchmark integrity

- Keep comparison inputs, validator, sampling, and run budget fixed while changing the tested variable.
- Record model/compiler/tool versions, seeds where applicable, command lines, and raw aggregate outputs.
- Use enough tasks to avoid conclusions dominated by a tiny visible set.
- Preserve a holdout when the candidate can be tailored to the benchmark.
- Diagnose harness failures separately from candidate failures.
- Do not extrapolate larger-model or production performance as measured fact; label it as an estimate and show assumptions.

## Review severity and convergence

### Blocking findings

Block completion for:

- a contradiction with the source of truth;
- wrong or misleading output on an in-scope path;
- data loss, credential exposure, unsafe mutation, or material security risk;
- a regression in a required existing behavior;
- an invalid acceptance oracle;
- missing end-to-end proof for the named outcome;
- non-reproducible evidence that is the sole basis for a decision.

A serious defect does not become minor because it predates the current diff. If the fix is outside the assignment, escalate its effect on the current deliverable and ask whether to expand scope, isolate the risk, or stop.

### Non-blocking findings

Normally defer:

- naming and formatting preferences;
- small local simplifications;
- speculative generalization without a current second consumer;
- unrelated legacy cleanup;
- additional nice-to-have tests after the required risk is covered;
- polish explicitly excluded by the user.

Record durable debt in the project's normal tracking system when authorized. Do not keep reopening a review with a different minor observation each round.

### Review passes

The first review may inspect the complete acceptance surface. Later passes should verify:

- previously blocking findings;
- code and contract surfaces changed since the prior pass;
- regressions caused by those changes;
- new evidence that could alter the verdict.

Do not repeat a full review merely because a new commit exists. Do not suppress a newly discovered blocker merely because it is late.

## Verification economics

Build a verification ladder from cheap and local to expensive and broad:

1. static checks and contract validation;
2. focused unit or component tests;
3. integration tests for changed boundaries;
4. end-to-end, device, provider, or benchmark runs;
5. broad matrices and long-running suites.

Choose the lowest rung that can falsify the material risk, then climb only for residual risk. State omitted coverage. A fixed full-suite ritual is not a substitute for risk analysis, and cost optimization is not permission to remove the only real proof.

Before setting a hard target such as branch coverage, latency, accuracy, or cost, measure the baseline and determine whether the target reflects product risk. If not, propose a staged threshold or a different observable.

## Stop policy

Declare complete only when:

- the product outcome is demonstrated on the agreed surface;
- the evidence is produced by a validated oracle;
- every blocking finding is resolved or explicitly accepted by the authority owner;
- skipped and excluded surfaces are named;
- the result is reproducible enough for the decision it supports.

Stop additional work when only non-blocking polish remains. Preserve it as a bounded follow-up rather than expanding the current assignment.

## Escalation format

When a decision is required, report:

- the exact conflict or missing authority;
- the choices that remain;
- product, risk, schedule, and cost impact of each;
- the recommended choice and why;
- the narrow work that can safely continue;
- the action that must wait for authorization.

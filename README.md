# Ex Machina Skills

This repository contains two complementary Codex skills for governing agentic engineering work:

| Skill | Role | Use it when |
|---|---|---|
| **Anton Ex Machina** | Operates an installed Arkestr CLI as an evidence-driven product owner. | Work must be shaped, observed, audited, or recovered through Arkestr. |
| **Evgeny Ex Machina** | Applies spec-first, adversarial, acceptance-driven product and engineering governance. | Scope, evidence, review severity, verification cost, or the stop decision is consequential. |

Neither skill is an implementation agent, scheduler, or blanket permission to mutate repositories, orchestrators, production systems, or external services.

## How the roles fit together

```text
product decision
      ↓
Evgeny Ex Machina
outcome · source of truth · scope · acceptance · stop policy
      ↓
Anton Ex Machina
Arkestr objective · observation · audit · authorized recovery
      ↓
arkestr CLI --dir WORKSPACE
      ↓
Arkestr roles, workers, forge, code, tests, and artifacts
```

Evgeny can be used without Arkestr. Anton is the concrete Arkestr adapter. When both are used, Evgeny decides what must be true for the product; Anton preserves that contract while operating Arkestr.

## What Anton Ex Machina does

Anton helps an agent:

- turn a product decision into a compact Arkestr objective;
- keep product authority separate from implementation decomposition;
- inspect live issues, runs, bots, events, requests, and role contracts;
- distinguish observations, inferences, and proposed actions;
- audit completion against code, tests, artifacts, and end-to-end acceptance;
- diagnose dispatch gaps, stale review inputs, false completion, and non-convergent loops;
- propose the smallest authorized recovery without silently changing product semantics.

Anton invokes the installed `arkestr` executable through the host's shell or command-execution tool. There is no hidden MCP server or remote API embedded in this repository.

Read [Anton Ex Machina](anton-ex-machina/SKILL.md) and its [Arkestr CLI contract](anton-ex-machina/references/arkestr-cli.md).

## What Evgeny Ex Machina does

Evgeny helps an agent:

- turn vague work and refactors into observable product outcomes;
- identify the authoritative specification and explicit exclusions;
- audit generated tests, benchmarks, and evaluation harnesses before trusting them;
- demand real, reproducible artifacts instead of plausible completion claims;
- classify findings by product impact and prevent minor issues from blocking forever;
- make repeat reviews converge on blockers, deltas, and regressions;
- calibrate expensive verification to the risk surface;
- stop when the agreed outcome is proven and escalate exact unresolved decisions.

Read [Evgeny Ex Machina](evgeny-ex-machina/SKILL.md) and its detailed [governance policy](evgeny-ex-machina/references/governance.md).

## Prerequisites

For both skills:

- Codex or another skill-compatible agent that discovers skills from `.agents/skills`.

For live Anton workflows:

- an installed Arkestr CLI available as `arkestr` on `PATH`;
- an explicit Arkestr workspace path.

Verify Arkestr independently:

```sh
command -v arkestr
arkestr --version
arkestr --help
```

If Arkestr is unavailable, Anton can still review requirements or draft an objective, but it must not claim to know live orchestration state. Evgeny has no Arkestr dependency.

## Install for your user account

Clone the repository once:

```sh
git clone https://github.com/egavrin/anton-ex-machina.git \
  "$HOME/.local/share/ex-machina-skills"
mkdir -p "$HOME/.agents/skills"
```

Install both skills:

```sh
ln -s "$HOME/.local/share/ex-machina-skills/anton-ex-machina" \
  "$HOME/.agents/skills/anton-ex-machina"
ln -s "$HOME/.local/share/ex-machina-skills/evgeny-ex-machina" \
  "$HOME/.agents/skills/evgeny-ex-machina"
```

You may link only the skill you need. Restart Codex if it is not discovered in the current session.

Update later with:

```sh
git -C "$HOME/.local/share/ex-machina-skills" pull --ff-only
```

If you already installed Anton from the earlier documented path, that installation remains valid; only the clone directory name in these examples changed.

## Install for one project

From the project root:

```sh
git clone https://github.com/egavrin/anton-ex-machina.git .ex-machina-skills
mkdir -p .agents/skills
ln -s ../../.ex-machina-skills/anton-ex-machina \
  .agents/skills/anton-ex-machina
ln -s ../../.ex-machina-skills/evgeny-ex-machina \
  .agents/skills/evgeny-ex-machina
```

Commit these links only if the team intentionally wants the setup shared. Otherwise keep the clone and links local. If symbolic links are unavailable, copy the chosen skill directory into `$HOME/.agents/skills/` or the project's `.agents/skills/`; copied installations must be recopied to receive updates.

## Verify installation

Test Evgeny without mutating anything:

```text
Use $evgeny-ex-machina to review this proposed task. Identify the product outcome, source of truth, scope, exclusions, valid acceptance evidence, blockers, and stop condition. Do not implement it.
```

Test Anton in research-only mode:

```text
Use $anton-ex-machina to inspect this Arkestr workspace in research-only mode.
Workspace: /absolute/path/to/workspace
Report observations, inferences, blockers, and whether authorization is needed.
```

The Anton test should discover the CLI, bind commands to the explicit workspace, and avoid state-changing commands. The Evgeny test should challenge unsupported acceptance without inflating the task.

## Typical prompts

Frame a product-valued task:

```text
Use $evgeny-ex-machina to turn this refactor proposal into a bounded product contract. If it has no observable value, say so. Define a trustworthy acceptance oracle and the point where work should stop.
```

Audit generated tests or a benchmark:

```text
Use $evgeny-ex-machina to audit this suite before implementation. Map each expected result to the specification, identify circular or permissive checks, and separate harness failures from candidate failures.
```

Drive a review to convergence:

```text
Use $evgeny-ex-machina to review this change. Separate blocking product defects, non-blocking debt, and decisions that require me. On later passes, focus on prior blockers and changed surfaces.
```

Prepare an Arkestr objective without submitting it:

```text
Use $evgeny-ex-machina to define the product contract, then use $anton-ex-machina in draft-only mode to turn it into a compact Arkestr objective. Keep decomposition with Arkestr and do not submit anything.
```

Audit an Arkestr completion claim:

```text
Use $anton-ex-machina to inspect the live workspace and $evgeny-ex-machina to decide whether the product outcome is genuinely proven. Reconcile the objective, code, tests, skips, artifacts, and run provenance.
```

## Anton authority modes

Anton fixes one authority mode from the user's latest explicit instruction:

| Mode | Allowed behavior |
|---|---|
| Research only | Inspect and report. No edits, submissions, dispatch, approvals, resets, or merges. |
| Draft only | Prepare an objective, review, recovery note, command, or diff. Do not apply or send it. |
| Execute | Perform only the explicitly authorized mutation and its natural verification. |

Authorization is local, not contagious. Permission to submit an objective does not authorize running workers; permission to repair one issue does not authorize editing Arkestr.

The commands `arkestr status`, `bots`, `log`, `show`, `roles`, `requests`, and `wiki` are the documented observation surface. Commands including `submit`, `issue`, `poll`, `run`, `watch`, `simulate`, `answer`, `grant`, `deny`, and `cmd` are state-changing. In particular, `arkestr poll` is not a harmless refresh.

## Repository layout

```text
.
├── AGENTS.md
├── README.md
├── anton-ex-machina/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/
└── evgeny-ex-machina/
    ├── SKILL.md
    ├── agents/openai.yaml
    └── references/
        ├── examples.md
        ├── governance.md
        └── playbooks.md
```

Each `SKILL.md` is the entrypoint and routes to detailed references only when needed.

## Privacy

This public repository contains only generalized skills, synthetic examples, public installation documentation, and contributor guidance. It does not contain source conversations, task or run identifiers, raw logs, private repository paths, customer data, credentials, or an evidence corpus.

Private sessions may suggest candidate rules, but a rule enters the repository only after it is generalized and reviewed. Public examples are written from scratch and cannot be used to reconstruct a source session.

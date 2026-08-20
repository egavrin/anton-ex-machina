# Anton Ex Machina

Anton Ex Machina is a Codex skill for operating Arkestr as an evidence-driven product owner. It turns product intent into bounded objectives, observes execution without accidentally changing it, challenges false completion signals, diagnoses orchestration failures, and proposes the smallest authorized recovery.

It is a control and governance layer around Arkestr. It is not another implementation agent, not an alternate scheduler, and not blanket permission to edit the project, forge, or orchestrator.

## What the skill does

Anton Ex Machina helps an agent:

- turn a product decision into a compact Arkestr objective;
- keep product authority separate from implementation decomposition;
- inspect live issues, runs, bots, events, requests, and role contracts;
- distinguish observations, inferences, and proposed actions;
- audit completion against real code, tests, artifacts, and end-to-end acceptance;
- detect stale review input, fake progress, dispatch gaps, and non-convergent loops;
- stop before product semantics or acceptance are weakened for a green result;
- escalate with an exact target, effect, verification, rollback, and authorization request.

## How it connects to Arkestr

The skill calls the installed `arkestr` CLI through the host agent's shell or command-execution tool:

```text
user product intent
        ↓
Anton Ex Machina skill
        ↓
host shell / command tool
        ↓
arkestr CLI --dir WORKSPACE
        ↓
Arkestr workspace, forge, roles, and workers
```

There is no hidden MCP dependency and no remote API embedded in this repository. Arkestr is a separate prerequisite and is not bundled here.

The skill treats these as read-only observation commands:

- `arkestr status`
- `arkestr bots`
- `arkestr log`
- `arkestr show`
- `arkestr roles`
- `arkestr requests`
- `arkestr wiki`

It treats `submit`, `issue`, `poll`, `run`, `watch`, `simulate`, `answer`, `grant`, `deny`, and `cmd` as state-changing. In particular, `arkestr poll` is not a harmless refresh: it may claim, dispatch, and reconcile work. See [the CLI contract](anton-ex-machina/references/arkestr-cli.md) for the full safety map.

## Prerequisites

- Codex or another skill-compatible agent that discovers skills from `.agents/skills`.
- An installed Arkestr CLI available as `arkestr` on `PATH` for live orchestration work.
- An explicit path to the Arkestr workspace you intend to inspect or operate.

Verify the Arkestr prerequisite independently:

```sh
command -v arkestr
arkestr --version
arkestr --help
```

If Arkestr is unavailable, the skill can still review requirements and draft an objective, but it must not claim to know live orchestration state.

## Install for your user account

Clone this repository to a stable location and link the skill into your personal skill directory:

```sh
git clone https://github.com/egavrin/anton-ex-machina.git "$HOME/.local/share/anton-ex-machina"
mkdir -p "$HOME/.agents/skills"
ln -s "$HOME/.local/share/anton-ex-machina/anton-ex-machina" \
  "$HOME/.agents/skills/anton-ex-machina"
```

Restart Codex if the skill is not discovered in the current session.

To update later:

```sh
git -C "$HOME/.local/share/anton-ex-machina" pull --ff-only
```

## Install for one project

From the project root, clone the repository and link only the skill into the project's `.agents/skills` directory:

```sh
git clone https://github.com/egavrin/anton-ex-machina.git .anton-ex-machina
mkdir -p .agents/skills
ln -s ../../.anton-ex-machina/anton-ex-machina \
  .agents/skills/anton-ex-machina
```

Commit the link only if your team intentionally wants the repository-level skill setup to be shared. Otherwise add `.anton-ex-machina/` and the link to the project's local ignore rules.

If your environment does not support symbolic links, copy the `anton-ex-machina` directory into either `$HOME/.agents/skills/` or the project's `.agents/skills/` directory. A copied installation must be recopied to receive updates.

## Verify the installation

Start a new Codex task and invoke the skill explicitly:

```text
Use $anton-ex-machina to inspect this Arkestr workspace in research-only mode.
Workspace: /absolute/path/to/workspace
Report observations, inferences, blockers, and whether any authorization is needed.
```

The agent should identify the skill, verify the CLI, bind commands to the explicit workspace, and use only read-only commands unless you authorize a mutation.

## Typical prompts

Prepare an objective without submitting it:

```text
Use $anton-ex-machina in draft-only mode. Turn this product intent into a bounded Arkestr objective. Keep decomposition with Arkestr and show me unresolved product decisions.
```

Observe a run safely:

```text
Use $anton-ex-machina in research-only mode. Inspect the Arkestr workspace at /path/to/workspace. Do not poll, dispatch, answer requests, or edit state.
```

Audit a completion claim:

```text
Use $anton-ex-machina to audit whether EPIC-0123 is genuinely complete. Reconcile the objective, project state, configured verification, skipped tests, forge state, and actual run evidence.
```

Propose a recovery without applying it:

```text
Use $anton-ex-machina to diagnose this review loop. Give me the smallest recovery, exact target, expected effect, verification, and rollback. Do not change anything yet.
```

## Authority modes

The skill fixes one mode from the user's latest explicit instruction:

| Mode | Allowed behavior |
|---|---|
| Research only | Inspect and report. No edits, submissions, dispatch, approvals, resets, or merges. |
| Draft only | Prepare an objective, review, recovery note, command, or diff. Do not apply or send it. |
| Execute | Perform only the explicitly authorized mutation and its natural verification. |

Authorization is local, not contagious. Permission to submit an objective does not authorize running workers. Permission to repair one issue does not authorize editing Arkestr. Generic requests to continue mean continue the analysis, not mutate state.

## Operating model

The skill follows this loop:

```text
product decision
  → bounded Arkestr objective
  → Arkestr decomposition and execution
  → evidence-based supervision
  → minimal authorized intervention when necessary
  → independently verified product outcome
```

For a diagnosis or recovery proposal, it reports:

1. current observed state;
2. inferred root cause and alternatives ruled out;
3. product impact;
4. smallest next action;
5. authorization required;
6. observable verification;
7. adjacent layers that must not be touched.

## Repository layout

```text
anton-ex-machina/
├── AGENTS.md
├── README.md
└── anton-ex-machina/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        ├── arkestr-cli.md
        ├── examples.md
        ├── playbooks.md
        └── policy.md
```

Start with [SKILL.md](anton-ex-machina/SKILL.md). It routes to the CLI adapter, detailed policy, task-specific playbooks, and generic public examples only when needed.

## Privacy

This public repository contains only the skill and its public documentation. It does not contain source sessions, raw logs, message identifiers, private repository paths, or extracted customer/project data.

## Current status

This is the initial public operating-policy version. The installed Arkestr CLI remains the authority for command syntax, while the skill's authorization boundaries remain in force across versions. If the CLI surface differs, inspect `arkestr <command> --help`, preserve the safety model, and report the mismatch.

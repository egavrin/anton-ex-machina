# Anton Ex Machina

This file gives AI agents the repository-specific rules for developing and reviewing the Anton Ex Machina skill.

## Repository Identity

- **Name:** Anton Ex Machina
- **Purpose:** Publish and maintain one Codex skill that operates an installed Arkestr CLI as an evidence-driven product owner.
- **Primary formats:** Markdown skill instructions and YAML UI metadata.
- **Public boundary:** This repository contains only the skill, its public documentation, and repository-level development guidance.

## Repository Layout

```text
.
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

- `README.md` is the public installation and role guide.
- `anton-ex-machina/SKILL.md` is the skill entrypoint. Keep essential routing and safety constraints here.
- `anton-ex-machina/references/arkestr-cli.md` is the concrete adapter between the skill and the installed `arkestr` CLI.
- `anton-ex-machina/references/policy.md` contains the full operating, escalation, and stop policy.
- `anton-ex-machina/references/playbooks.md` contains task-specific workflows.
- `anton-ex-machina/references/examples.md` contains generic public examples only.
- `anton-ex-machina/agents/openai.yaml` contains optional UI metadata, not agent instructions.

Do not add a second skill, application code, an Arkestr copy, session exports, analysis reports, packaged archives, or unrelated project files unless the repository owner explicitly expands the repository's scope.

## Build, Test, and Run

There is no build step and no runtime service in this repository. Validate the skill from the repository root with the bundled skill validator when it is available:

```sh
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" anton-ex-machina
```

Always run these repository checks before committing:

```sh
git diff --check
git status --short
git diff --cached --name-only
git diff --cached
```

Also verify that every relative Markdown link resolves and review every staged file for private material. The validator checks structure and frontmatter; it does not prove policy quality, privacy, correct Arkestr behavior, or safe authorization boundaries.

For behavioral review, use hypothetical or disposable inputs. Do not connect a test to a live Arkestr workspace, dispatch work, answer requests, grant permissions, or mutate external state merely to exercise the skill.

## Architecture and Workflows

### Skill loading

The skill uses progressive disclosure:

```text
frontmatter name + description
  -> SKILL.md entrypoint
  -> one relevant reference
  -> host shell or command-execution tool
  -> installed arkestr CLI with an explicit --dir
```

Keep selection criteria concise in the frontmatter. Keep shared operating rules and reference routing in `SKILL.md`. Put conditional detail in the relevant reference instead of duplicating it across files.

### Arkestr integration

The concrete integration is the `arkestr` executable invoked through the host's shell or command-execution tool. There is currently no Arkestr MCP dependency and no embedded HTTP client.

- Discover the executable with `command -v arkestr`.
- Inspect `arkestr --version`, `arkestr --help`, and `arkestr <command> --help` before relying on syntax.
- Bind workspace operations to an explicit `--dir`.
- Preserve the distinction between observation commands and state-changing commands in `references/arkestr-cli.md`.
- Never describe `arkestr poll` as read-only; it may claim, dispatch, and reconcile work.
- If the installed CLI differs from the reference, update the public adapter from verified behavior while preserving authorization boundaries.

Do not add an MCP dependency to `agents/openai.yaml` unless a real Arkestr MCP server exists, its contract is available to intended users, and the repository owner explicitly chooses that integration. CLI prerequisites belong in the skill body and README because `openai.yaml` tool dependencies currently describe MCP tools, not arbitrary executables.

### Change workflow

1. Read `SKILL.md` and only the references affected by the requested change.
2. State the user-visible behavior or safety invariant being changed.
3. Make the smallest coherent edit; keep one rule in one authoritative file and link to it elsewhere.
4. Update `README.md` when installation, invocation, Arkestr integration, role, or public behavior changes.
5. Keep `agents/openai.yaml` aligned with the frontmatter and entrypoint.
6. Validate structure, links, privacy, and the full diff.
7. Stage only the exact intended paths. Do not use broad staging for this repository.

## Conventions and Pitfalls

### What may be added or changed

- Concise skill-selection language that improves correct activation.
- Product-level operating rules supported by repeatable behavior or an explicit product decision.
- Arkestr CLI details verified against the installed command surface.
- Playbooks that represent recurring, materially different workflows.
- Generic examples that clarify a non-obvious decision or safety boundary.
- Deterministic helper scripts only when repeated automation clearly justifies them; new scripts must be executed and tested.
- Public installation and usage documentation.

### What must not be published

- Raw or transformed chat sessions, run transcripts, prompts, recordings, or logs.
- Session, conversation, message, run, issue, merge-request, or customer identifiers copied from private material.
- Local absolute paths, private repository names or URLs, access tokens, credentials, environment values, or hashes used to identify private artifacts.
- Quotes, examples, timestamps, filenames, or event sequences that allow a private source session to be reconstructed.
- Corpus reports, evidence-basis documents, provenance maps, extraction notes, or analysis archives.
- Real customer or project code, requirements, tests, failures, or acceptance data.

Private material may inform a general rule, but only the generalized rule may enter this repository. Rewrite examples from scratch as generic scenarios. Do not claim a public example is evidence and do not describe how many private sessions supported a rule.

### Skill-writing rules

- Preserve the frontmatter name `anton-ex-machina` and keep the folder name identical.
- Keep the frontmatter description discriminating: state what the skill does, when to use it, and the key non-implementation boundary.
- Assume the agent is already capable. Add only non-obvious Arkestr, product-control, evidence, or authorization guidance.
- Do not turn one failure or preference into a universal rule. Require a repeated pattern, a verified tool invariant, or an explicit owner decision.
- Keep `SKILL.md` compact enough to serve as an entrypoint. Move substantial conditional procedures to `references/`.
- Link every reference from `SKILL.md` or another routed reference and state when it should be read.
- Do not add placeholder directories or documentation without a concrete role in the skill.
- Keep `agents/openai.yaml` strings quoted. Its `default_prompt` must mention `$anton-ex-machina` explicitly.
- Keep implicit skill discovery enabled unless the repository owner explicitly requests explicit-only invocation.

### Authorization and safety invariants

Do not weaken these without an explicit owner decision:

- Research-only work does not mutate project, forge, workspace, or Arkestr state.
- Draft-only work produces text or a proposed command but does not apply or send it.
- Execute mode authorizes only the exact mutation and target the user approved.
- Generic continuation language is not mutation authorization.
- `poll`, `run`, `watch`, `submit`, `issue`, `answer`, `grant`, `deny`, `cmd`, and simulation commands are never monitoring shortcuts.
- Product semantics, specifications, acceptance tests, live overlapping work, forge surgery, force operations, and Arkestr source changes require escalation.
- A closed issue, green headline, or reviewer verdict is not sufficient completion evidence by itself.
- A missing CLI or failed inspection must be reported honestly; never invent live state.

### Documentation boundaries

- Keep `README.md` user-facing and `AGENTS.md` contributor/agent-facing.
- Do not copy the complete policy into the README.
- Do not add a license or change licensing terms without an explicit repository-owner choice.
- Do not advertise Arkestr installation instructions that have not been made publicly available by Arkestr's owner.
- Use `Arkestr` for the product name and `arkestr` for the executable and command examples.

## Local Skills

- `anton-ex-machina/` is the only repository skill. Use it to operate Arkestr; do not treat it as authority to modify its own policy or to operate a live workspace during development.
- When available, use the system `skill-creator` skill for structural changes, frontmatter, references, and `agents/openai.yaml` validation.
- When changing this file or repository guidance, use a repository-guidance workflow such as `repo-modernizer` if available, while preserving the tighter privacy and scope rules above.

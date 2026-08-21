# Ex Machina Skills

This file provides repository-specific guidance to AI agents developing and reviewing the public skills in this repository.

## Repository Identity

- **Name:** Ex Machina Skills, published in the `anton-ex-machina` repository.
- **Purpose:** Maintain public Codex skills for product governance and Arkestr orchestration without publishing the private material that informed them.
- **Primary formats:** Markdown skill instructions and YAML UI metadata.
- **Public boundary:** Only generalized skills, synthetic examples, installation documentation, and repository-level development guidance belong here.

## Repository Layout

```text
.
├── AGENTS.md
├── README.md
├── anton-ex-machina/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/
│       ├── arkestr-cli.md
│       ├── examples.md
│       ├── playbooks.md
│       └── policy.md
└── gavrin-ex-machina/
    ├── SKILL.md
    ├── agents/openai.yaml
    └── references/
        ├── examples.md
        ├── governance.md
        └── playbooks.md
```

- `README.md` is the public installation and role guide.
- Each `SKILL.md` is a compact entrypoint containing selection language, shared invariants, and reference routing.
- `agents/openai.yaml` contains UI metadata, not agent instructions.
- `anton-ex-machina/references/arkestr-cli.md` is the concrete adapter to the installed `arkestr` CLI.
- `gavrin-ex-machina/references/governance.md` owns the detailed spec, acceptance, review, cost, escalation, and stop policy.

Do not add application code, an Arkestr copy, session exports, analysis reports, evidence-basis files, packaged archives, or unrelated project artifacts. A new skill requires an explicit repository-owner decision and must have a distinct repeated role rather than duplicating an existing skill.

## Build, Test, and Run

There is no build step or runtime service. Validate both skills from the repository root:

```sh
for skill in anton-ex-machina gavrin-ex-machina; do
  python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" "$skill"
done
```

Always run before committing:

```sh
git diff --check
git status --short
git diff --cached --name-only
git diff --cached
```

Also verify that every relative Markdown link resolves, `agents/openai.yaml` matches its skill, and every staged file passes the privacy review below. The validator checks structure and frontmatter; it does not prove policy quality, correct Arkestr behavior, behavioral selection, privacy, or authorization boundaries.

For behavioral review, use synthetic requests and disposable local artifacts. Do not connect tests to a live Arkestr workspace, dispatch work, grant permissions, publish externally, or mutate production merely to exercise a skill.

## Architecture and Workflows

### Progressive disclosure

Both skills use this loading path:

```text
frontmatter name + description
  -> SKILL.md entrypoint
  -> one relevant reference
  -> host tools, only when the task requires them
```

Keep selection criteria concise and discriminating in frontmatter. Keep shared operating invariants in `SKILL.md`. Put substantial conditional procedures and examples in references, link them from the entrypoint, and state when to read them.

### Role boundary

The two skills are complementary but not interchangeable:

- **Gavrin Ex Machina** governs the product outcome, source of truth, scope, acceptance oracle, review severity, verification economics, and stop decision. It has no required external tool.
- **Anton Ex Machina** translates a product contract into an Arkestr objective and safely observes or operates a live Arkestr workspace. It uses the installed `arkestr` executable through the host shell or command-execution tool.

Do not move Arkestr command syntax or state-mutation policy into Gavrin. Do not duplicate Gavrin's full governance policy inside Anton. When both skills apply, Gavrin decides what must be true and Anton handles the orchestration boundary.

### Arkestr integration

There is currently no Arkestr MCP dependency and no embedded HTTP client.

- Discover the executable with `command -v arkestr`.
- Inspect `arkestr --version`, `arkestr --help`, and `arkestr <command> --help` before relying on syntax.
- Bind workspace operations to an explicit `--dir`.
- Preserve the observation versus mutation map in `anton-ex-machina/references/arkestr-cli.md`.
- Never describe `arkestr poll` as read-only; it may claim, dispatch, and reconcile work.
- If the installed CLI differs from the reference, update the public adapter from verified behavior while preserving authorization boundaries.

Do not add an MCP dependency to `agents/openai.yaml` unless a real Arkestr MCP server exists, its contract is available to intended users, and the owner explicitly chooses that integration. CLI prerequisites belong in the skill and README because `openai.yaml` tool dependencies describe MCP tools, not arbitrary executables.

### Change workflow

1. Read the target `SKILL.md` and only the affected references.
2. State the user-visible decision or safety invariant being changed.
3. Make the smallest coherent edit and keep each rule in one authoritative file.
4. Update `README.md` when installation, role boundaries, invocation, integration, or public behavior changes.
5. Keep `agents/openai.yaml` aligned with frontmatter and entrypoint.
6. Validate structure, links, behavior, privacy, and the full diff.
7. Stage only exact intended paths; never use broad staging commands.

## Conventions and Pitfalls

### Skill-writing rules

- Preserve frontmatter names and keep each folder name identical to its `name`.
- Make descriptions say what the skill does, when it applies, and a meaningful exclusion that prevents likely misrouting.
- Assume the base agent is capable. Include only non-obvious product-control, evidence, review, Arkestr, or authorization guidance.
- Do not turn one failure or personal preference into a universal rule. Require a repeated pattern, verified tool invariant, explicit owner decision, or clear safety boundary.
- Keep entrypoints compact. Route substantial modes, examples, schemas, or procedures to references.
- Avoid duplicate rules across README, entrypoints, and references; user documentation may summarize but must not become a second policy authority.
- Do not add placeholder directories, generic tutorials, or scripts without a repeated deterministic need.
- Keep all `agents/openai.yaml` strings quoted. Each `default_prompt` must explicitly mention its `$skill-name`.
- Keep implicit invocation enabled unless the owner explicitly requests explicit-only invocation.

### Public privacy boundary

Never publish:

- raw or transformed chats, task histories, prompts, recordings, screenshots, command outputs, or logs;
- conversation, task, message, run, issue, merge-request, customer, or account identifiers copied from private material;
- local absolute paths, private repository names or URLs, credentials, tokens, environment values, or identifying hashes;
- quotes, timestamps, filenames, metrics, or event sequences that allow a private source session to be reconstructed;
- corpus reports, evidence matrices, provenance maps, extraction notes, or analysis archives;
- real customer or private project code, requirements, tests, failures, usage data, or acceptance results.

Private material may inform a candidate rule, but only a generalized rule may enter this repository. Rewrite examples from scratch. Do not claim a public example is evidence and do not disclose how many private sessions supported a rule.

Before staging, search the changed files for secrets, absolute paths, thread/run identifiers, private names, and copied phrasing. Review the entire staged diff manually even when automated scanning is clean.

### Authorization and safety invariants

Do not weaken these without an explicit owner decision:

- Research-only work does not mutate project, forge, workspace, Arkestr, or external state.
- Draft-only work produces text or a proposed action but does not apply or send it.
- Execute mode authorizes only the exact mutation and target approved by the user.
- Generic continuation language is not mutation authorization inside Anton's authority model.
- Arkestr `poll`, `run`, `watch`, `submit`, `issue`, `answer`, `grant`, `deny`, `cmd`, and simulation commands are never monitoring shortcuts.
- A closed issue, green headline, reviewer verdict, generated test, or screenshot is not sufficient completion evidence by itself.
- Product semantics, acceptance changes, live overlapping work, forge surgery, force operations, and Arkestr source changes require explicit handling at the correct authority boundary.
- A missing tool or failed inspection must be reported honestly; never invent live state or orchestration provenance.

### Documentation and compatibility

- Keep `README.md` user-facing and `AGENTS.md` contributor/agent-facing.
- Do not add or change license terms without an explicit owner choice.
- Do not advertise Arkestr installation instructions that its owner has not published.
- Use `Arkestr` for the product name and `arkestr` for the executable and commands.
- Preserve documented installation paths or clearly document compatibility when changing repository layout.

## Local Skills

- `anton-ex-machina/`: use for live or drafted Arkestr orchestration; it is not authority to modify its own policy or to operate a live workspace during skill development.
- `gavrin-ex-machina/`: use for consequential product framing, acceptance design, evidence audit, review convergence, and stop/escalation decisions; do not activate it for routine low-risk edits that need no governance layer.
- Use the system `skill-creator` skill for structural changes, frontmatter, references, and `agents/openai.yaml` validation.
- Use a repository-guidance workflow such as `repo-modernizer` when substantially changing this file or the repository's skill architecture, while preserving the tighter privacy and compatibility rules above.

# Arkestr CLI Contract

## Purpose

Anton Ex Machina operates Arkestr through the `arkestr` command-line interface by using the host agent's shell or command-execution tool. The skill itself is an operating policy; it does not provide the Arkestr executable, create an MCP server, or define a hidden remote integration.

Arkestr must already be installed and available on `PATH`. This repository does not bundle or install it.

## Discovery before use

Perform these checks before the first Arkestr operation in a task:

```sh
command -v arkestr
arkestr --version
arkestr --help
```

Before any state-changing command, inspect that command's installed help:

```sh
arkestr <command> --help
```

If discovery fails:

1. report which dependency is missing;
2. remain in research or draft mode;
3. do not install Arkestr without explicit authorization;
4. do not invent command output or claim that Arkestr state was inspected.

## Workspace binding

Use the workspace path provided by the user or established by the current task. Pass it explicitly to workspace commands:

```sh
arkestr status --dir /absolute/path/to/workspace
```

Do not search an entire home directory for workspaces, silently switch to another workspace, or rely on the current directory when more than one workspace may be relevant. Echo the resolved workspace in the handoff so the user can verify the target.

## Read-only observation surface

These commands inspect Arkestr state without intentionally dispatching or editing work:

| Command | Purpose |
|---|---|
| `arkestr status --dir WORKSPACE` | Show the board, issues, merge requests, and bots. |
| `arkestr bots --dir WORKSPACE` | Show registered bots and their current assignments. |
| `arkestr log --limit N --dir WORKSPACE` | Read recent notification-bus events. |
| `arkestr show ID --dir WORKSPACE` | Inspect one issue or merge request and its related notes or reviews. |
| `arkestr roles [ROLE]` | List role briefs or inspect one role contract. |
| `arkestr requests --dir WORKSPACE` | List human-in-the-loop requests and their status. |
| `arkestr wiki [SLUG] --dir WORKSPACE` | List or inspect design and project wiki pages. |

Use the smallest set that answers the question. Redact secrets and sensitive content from summaries.

`arkestr doctor --dir WORKSPACE` performs diagnostics and may check model connectivity. It can therefore create network or model-provider activity even though it does not intentionally edit the forge. Explain that side effect before using it when the user's authority or environment makes it material.

## State-changing surface

Do not invoke any command in this section unless the user has explicitly authorized the exact effect and target.

| Command | State-changing effect |
|---|---|
| `arkestr init ...` | Creates or initializes a workspace and may clone a repository. |
| `arkestr submit TITLE --body BODY --dir WORKSPACE` | Creates an epic for Arkestr decomposition. |
| `arkestr issue ... --dir WORKSPACE` | Creates a task directly and bypasses normal objective decomposition. |
| `arkestr poll --dir WORKSPACE` | Forces one engine pass that may claim, dispatch, and reconcile work. |
| `arkestr run --dir WORKSPACE` | Drains the board and dispatches runs until idle. |
| `arkestr watch --dir WORKSPACE` | Starts a worker that repeatedly drains the forge when it changes. |
| `arkestr simulate ... --dir WORKSPACE` | Creates or changes simulation workspace state and runs scripted work. |
| `arkestr web --simulate ...` | Serves the UI and can drive simulated polls. |
| `arkestr answer REQ_ID BODY --dir WORKSPACE` | Answers a human-in-the-loop request. |
| `arkestr grant REQ_ID [--once] --dir WORKSPACE` | Approves a permission request. |
| `arkestr deny REQ_ID --dir WORKSPACE` | Denies a permission request. |
| `arkestr cmd TEXT --dir WORKSPACE` | Queues a command for the orchestrator. |

Starting `arkestr web` without `--simulate` is process and network activity even when used only as a dashboard. Do not start a persistent server unless requested.

## Authorization protocol

Before a state-changing call, state:

1. the exact command, with secrets redacted;
2. the exact workspace;
3. the intended state transition;
4. why that transition is the smallest sufficient action;
5. how success will be verified;
6. how to stop or recover if the result is unexpected.

Authorization is command- and target-specific. Approval to submit an objective does not approve running workers. Approval to run does not approve answering or granting a later request.

## Safe monitoring sequence

A normal research-only snapshot can use:

```sh
arkestr status --dir WORKSPACE
arkestr bots --dir WORKSPACE
arkestr log --limit 50 --dir WORKSPACE
arkestr requests --dir WORKSPACE
```

Follow with `arkestr show ID --dir WORKSPACE` only for the issues or merge requests needed to resolve a contradiction. Do not call `poll`, `run`, or `watch` to make the board appear current.

## Version drift and command failure

The installed CLI is the runtime authority for syntax. If its help differs from this adapter:

- prefer the installed help for syntax;
- preserve this skill's authorization boundaries;
- report the mismatch instead of silently substituting a more powerful command.

A transient read failure may be retried once with the same target. After repeated failure, unknown partial execution, or a state-changing command whose result cannot be confirmed, stop and report an indeterminate state. Never compensate with a broader command.

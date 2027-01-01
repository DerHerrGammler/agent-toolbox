# Orchestrator-Team

An agent set for OpenCode V2 with one orchestrator and six subagents.

## Agents

| Agent             | Task                                                   | Model                  | Reasoning |
| ----------------- | ------------------------------------------------------ | ---------------------- | --------- |
| `orchestrator`    | Plan, delegate, review; perform micro-edits itself     | `openai/gpt-6.3-astra` | `high`    |
| `code-explorer`   | Find existing code and relationships                   | `openai/gpt-6-luna`    | `low`     |
| `researcher`      | Research external documentation and APIs               | `openai/gpt-6.1-terra` | `medium`  |
| `worker-light`    | Small, unambiguous tasks                               | `openai/gpt-6-luna`    | `medium`  |
| `worker-standard` | Independent problem solving and regular implementation | `openai/gpt-6.2-sol`   | `medium`  |
| `worker-advanced` | Demanding reasoning and difficult technical tradeoffs  | `openai/gpt-6.2-sol`   | `high`    |
| `worker-deep`     | Exceptional reasoning and complex invariants           | `openai/gpt-6.3-astra` | `medium`  |

The orchestrator selects the lowest capable worker for each bounded task.
Consequential decisions require human authorization. See the [orchestrator
prompt](agents/orchestrator.md) for routing and delegation rules and
[`agents/`](agents/) for individual roles and permissions.

## Prerequisites

OpenCode V2 with access to the configured models; for the researcher
additionally web access and a search provider.

## Installation

Run either Linux example from the repository root.
**Install all seven `.md` files flat:** subdirectories change agent IDs.
Back up conflicting files or configuration entries first.

### Global as a copy

```bash
agent_dir="${XDG_CONFIG_HOME:-$HOME/.config}/opencode/agents"
mkdir -p "$agent_dir"
cp --remove-destination -i agents/orchestrator-team/agents/*.md "$agent_dir/"
```

The copy command prompts before overwriting. Updates must be copied again.

### Global as symlinks

```bash
agent_dir="${XDG_CONFIG_HOME:-$HOME/.config}/opencode/agents"
mkdir -p "$agent_dir"
for file in "$PWD"/agents/orchestrator-team/agents/*.md; do
  ln -s "$file" "$agent_dir/"
done
```

Existing targets are not replaced. The checkout must stay in the same location;
reload changes in OpenCode with `/reload` if needed.

### Usage

In a new session, select agent `orchestrator` and model
`openai/gpt-6.3-astra#high` via `/models` separately. Configuration overrides
do not change the model of an existing main session.

### Overriding models

Override models per agent in local configuration, not via the top-level
`model` entry. Prompts, roles and permissions stay unchanged. Check available
models and reasoning variants via `/models`; reasoning levels are not
equivalent across models. Verify tool calling, rate limits and data handling
before using another provider with private project context.

#### Project-level

In the project-level `opencode.jsonc` or `.opencode/opencode.jsonc`, for example:

```jsonc
{
    "$schema": "https://opencode.ai/config.json",
    "agents": {
        "worker-standard": {
            "model": "github-copilot/gpt-6.1-terra#high",
        },
    },
}
```

#### User-wide

Global Markdown agents take precedence over global `opencode.jsonc` model
settings. Save the same override structure to `agent-models.jsonc` and load
it via `OPENCODE_CONFIG`:

**Warning:** This stops the service. Check existing `OPENCODE_CONFIG` and
running work before changing it.

```bash
config_dir="${XDG_CONFIG_HOME:-$HOME/.config}/opencode"
opencode service set env OPENCODE_CONFIG "$config_dir/agent-models.jsonc"
opencode service start
```

Check: `opencode api get /api/agent` shows the actually loaded models.
Verified with OpenCode 2.2.4.

## Optional extensions

- **Skills:** [Install separately](../../README.md#skills). Installed
  skills are approved, subject to role rules and permissions.
- **MCP:** Optional MCP servers are configured separately; only the orchestrator
  may toggle connections. Tool access requires separate approval.

### Granting additional tool permissions

Agent permissions deny by default. Add machine- and tool-specific grants in
local configuration (e.g. the [user-wide override file](#user-wide)):

```jsonc
{
    "agents": {
        "orchestrator": {
            "permissions": [
                { "action": "example_tool_*", "resource": "*", "effect": "allow" },
                { "action": "example_tool_delete", "resource": "*", "effect": "ask" },
            ],
        },
    },
}
```

Replace `example_tool` with the prefix of a tool from your installation.
Repeat per agent. For global Markdown agents, local grants follow agent rules;
the last match wins. Place narrower rules after wildcards. Project-local agents
load after project configuration and cannot be extended this way. Rules for
uninstalled tools are inert. Verify ordering with `opencode debug agents`.

## Important limits

- Explorer and researcher are read-only. Workers run shell commands with user
  privileges, not in a sandbox; `sudo*` is blocked. The orchestrator's shell
  is limited to read-only `git status` and `git diff`.
- External directories require approval except `/tmp/opencode/*` (create or
  adjust as needed). Editing `.env` files requires approval except
  `*.env.example`; reads do not. Shell editing restrictions are prompt rules.
  Keep secrets out of reports and external requests; reads may enter model context.
- Permissions can be overridden by configuration. Task boundaries, micro-edits,
  analysis-only mode and one writer per checkout are prompt rules, not isolation.
  Agents share the filesystem; orchestrator and workers generally have edit rights.
  Use policies or managed configuration for hard limits.

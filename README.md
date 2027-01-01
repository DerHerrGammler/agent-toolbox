<div align="center">
  <img src="assets/logo.webp" alt="Agent Toolbox logo" width="160">
  <h1>Agent Toolbox</h1>
</div>

A collection of reusable building blocks for AI agents,
including agent sets, skills, and plugins.

The installation instructions initially target OpenCode on Linux.

## Contents

This public repository contains a selection of the Agent Toolbox.
Additional components will be published over time.

- [Agents](agents/): Specialized AI agents and cooperating agent sets
  for different tasks and workflows.
- [Skills](skills/): Reusable instructions and resources for
  specific tasks.
- [Plugins](plugins/): Extensions that add functionality to agent
  harnesses.

## Installation

The following examples assume you have cloned the repository
and are running commands from its root directory.

### Agents

Install an entire agent set so that routing and delegation permissions match.
Each set's README documents installation, prerequisites, optional extensions,
and security boundaries.

See [agents/](agents/) for the sets published in this repository.

### Skills

A skill is a directory with a `SKILL.md` and optionally further files. Always
install the entire directory. The skills included here can be found under
[skills/](skills/).

Install individual skills globally for your user or for a project, either as a
copy or as a symlink. You can also link the repository's complete `skills/`
directory into a skills directory to make all published skills available at
once. Supported locations and symlink handling depend on the harness; see the
official [Skills documentation](https://opencode.ai/docs/skills/).

For example, for OpenCode:

```bash
mkdir -p ~/.agents/skills

# Copy one skill
cp -r skills/renovate/renovate-review ~/.agents/skills/

# Link one skill
ln -sT "$(pwd)/skills/renovate/renovate-review" \
  ~/.agents/skills/renovate-review

# Link the complete skills directory
ln -sT "$(pwd)/skills" ~/.agents/skills/agent-toolbox
```

A copy stays independent of the checkout and must be updated manually. A symlink
follows updates to the checkout. Check for existing installations before
overwriting, and avoid duplicate skill IDs unless you want a targeted override.

Alternatively, install skills using the [skills.sh CLI](https://skills.sh/):

```bash
npx skills add DerHerrGammler/agent-toolbox --skill renovate-review
```

Use `-g` to install globally. See the
[skills.sh CLI documentation](https://skills.sh/docs/cli) for available harnesses
and further options.

### Plugins

Setup depends on the respective plugin and harness. Installation instructions,
prerequisites, security boundaries, and tests are documented in each plugin's
README.

See [plugins/](plugins/) for the plugins in this repository.

## License

The public release of Agent Toolbox is available under the MIT License.

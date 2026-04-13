# Setup

**Canonical:** `SKILL.md` is the canonical source for agent behavior. If this document conflicts with `SKILL.md`, follow `SKILL.md`.

This memory system is designed to work in two modes:

- **Agent Skill (recommended when supported):** Install this folder as an Agent Skill so compatible agents can load instructions on demand.
- **Drop-in (fallback if skills are not supported):** Copy `agent-memory-system/` into your repository and commit it.

When installing a skill or adding agent instructions, follow your agent/tool's official documentation. Tool UIs, file locations, and supported formats change over time.

## Why "Agent Skill" Depends on Tooling

The core of this project is the on-disk `agent-memory-system/` folder. Any agent that can read and edit files can use it, even if it does not support the Agent Skills standard.

Installing this as an Agent Skill is an instruction-delivery mechanism that only works if your tool supports Agent Skills:

- Not all tools support Agent Skills (or they support a different mechanism for agent instructions).
- A skill install does not replace the need for repository access. The agent still needs to read and update `agent-memory-system/*.md` in your repo.
- Drop-in is the most portable setup and requires the fewest tool-specific steps.

## Agent Skill Install (Recommended When Supported)

Agent Skills are folders containing a `SKILL.md` plus any resources. To install this as a skill, place the folder that contains `SKILL.md` into your agent's "skills" directory.

### Tool-Specific Notes

Follow your agent/tool's official documentation for how to install/enable skills and where to place repository instructions (locations and file names vary by tool and change over time).

Useful starting points:

- Trae docs: https://docs.trae.ai/
- Claude Code (CLAUDE.md): https://www.claude.com/blog/using-claude-md-files
- GitHub Copilot (repository instructions): https://docs.github.com/copilot/how-tos/configure-custom-instructions/add-repository-instructions
- Replit Agent docs: https://docs.replit.com/replitai/agent

## Drop-In Install (Fallback)

1. Copy `agent-memory-system/` into the root of your target repository.
2. Commit it to version control.
3. Tell your agent (via its instruction file or chat) to read and follow `SKILL.md`.

### Suggested Agent Instruction Snippet (Drop-In)

Copy/paste this into your tool's instruction mechanism (examples below). This is the most reliable way to get consistent behavior across tools that do not support Agent Skills.

```text
Project uses a repo-local memory system in agent-memory-system/.
Read and follow SKILL.md for the workflow, file roles, and update rules.
Never store secrets in agent-memory-system/.
```

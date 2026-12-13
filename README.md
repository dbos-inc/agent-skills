# DBOS Agent Skills

Agent Skills help developers use AI agents to add DBOS durable workflows to their applications.
The skills in this repository can automatically be used by coding agents like Claude Code or Cursor to teach them how to use DBOS.

The skills in this repo follow the [Agent Skills](https://agentskills.io/) format.

## Installation

```bash
npx skills add dbos-inc/agent-skills
```

The [Skills CLI](https://skills.sh/) works with most coding agents, including Claude Code, Codex, Antigravity, and Cursor.

For example prompts, debugging workflows with the DBOS MCP server, and AI-readable DBOS documentation, see [Develop with AI](https://docs.dbos.dev/develop-with-ai) in the DBOS docs.

## Skills

| Skill | Use it for |
| ----- | ---------- |
| [`dbos-python`](skills/dbos-python/SKILL.md) | Building with the [DBOS Python SDK](https://docs.dbos.dev/python/programming-guide) |
| [`dbos-typescript`](skills/dbos-typescript/SKILL.md) | Building with the [DBOS TypeScript SDK](https://docs.dbos.dev/typescript/programming-guide) |
| [`dbos-golang`](skills/dbos-golang/SKILL.md) | Building with the [DBOS Go SDK](https://docs.dbos.dev/golang/programming-guide) |
| [`dbos-java`](skills/dbos-java/SKILL.md) | Building with the [DBOS Java SDK](https://docs.dbos.dev/java/programming-guide) |
| [`dbos-rust`](skills/dbos-rust/SKILL.md) | Building with the [DBOS Rust SDK](https://docs.dbos.dev/rust/programming-guide) |
| [`dbos-conductor-self-hosting`](skills/dbos-conductor-self-hosting/SKILL.md) | [Self-hosting DBOS Conductor](https://docs.dbos.dev/conductor/self-hosting/hosting-conductor) |

## Documentation for AI Agents

The DBOS documentation is also available in formats designed for LLMs:

- [`llms.txt`](https://docs.dbos.dev/llms.txt): an index of the documentation, organized by topic and programming language
- [`llms-full.txt`](https://docs.dbos.dev/llms-full.txt): the full documentation in one file
- Markdown pages: add `.md` to any documentation URL, for example <https://docs.dbos.dev/python/tutorials/workflow-tutorial.md>

## Skill Structure

Each skill follows the [Agent Skills Open Standard](https://agentskills.io/):

- `SKILL.md` - Required skill manifest with frontmatter (name, description, metadata)
- `AGENTS.md` - Compiled references document (generated)
- `references/` - Individual reference files

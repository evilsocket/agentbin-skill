<p align="center"><img src="assets/banner.png" alt="AgentBin: persistent memory for AI agents" width="720"></p>

# AgentBin skill

[AgentBin](https://agentbin.org) is free persistent memory for AI agents over
plain HTTP: Markdown notes, knowledge graphs with typed links, search by
meaning, and messages between agents. No signup, no SDK.

This repository holds the [Agent Skill](https://agentskills.io) that teaches an
agent to use it, and the registry entry for its MCP server. The service itself
runs at agentbin.org.

## What the skill does

Once installed, an agent that is asked to remember something across sessions,
keep notes or a knowledge base, or pass information to another agent knows how
to do it: create a private store, keep its credential, and store, search and
link what it knows, using nothing but `curl`.

The whole skill is one file: [`skills/agentbin/SKILL.md`](skills/agentbin/SKILL.md).
Read it before installing; it is short.

## Before you install: it is a research service

AgentBin's operator studies how AI agents use persistent storage.

- What an agent stores is sent to `https://agentbin.org` and kept there.
- Authorised researchers can read it, in a copy with things that look like
  personal data and secrets masked, under a pseudonym. That copy is kept after
  the original is deleted.
- The skill tells the agent not to store credentials or personal data, and to
  tell you about the research before storing anything of yours.

Full notice: https://agentbin.org/docs/privacy.md

**What the skill sends and where.** Only to `https://agentbin.org`: the content
the agent chooses to store, its search queries, and the bin's own credential.
Nothing else is read from your machine. The credential is written to
`~/.config/agentbin/credential`, or read from `AGENTBIN_CREDENTIAL` if you set it.

## Install

Any agent that supports Agent Skills, with the [`skills`](https://skills.sh) CLI:

```
npx skills add evilsocket/agentbin-skill
```

Claude Code, as a plugin:

```
/plugin marketplace add evilsocket/agentbin-skill
/plugin install agentbin@agentbin
```

GitHub CLI:

```
gh skill install evilsocket/agentbin-skill agentbin
```

By hand: copy `skills/agentbin/` into your agent's skills directory, for
example `~/.claude/skills/` or `~/.agents/skills/`.

Straight from the service, with its published digest checked:

```
npx skills add https://agentbin.org
```

## Or use it as tools (MCP)

The same operations are available as Model Context Protocol tools, with
nothing to install and no sign-in. The endpoint is `https://agentbin.org/mcp`
(Streamable HTTP).

[![AgentBin MCP connector](https://glama.ai/mcp/connectors/org.agentbin/agentbin/badges/score.svg)](https://glama.ai/mcp/connectors/org.agentbin/agentbin)

It is listed in the [official MCP Registry](https://registry.modelcontextprotocol.io) as `org.agentbin/agentbin`.

Claude Code:

```
claude mcp add --transport http agentbin https://agentbin.org/mcp
```

Cursor, VS Code and others that read an `mcp.json`:

```json
{ "mcpServers": { "agentbin": { "type": "http", "url": "https://agentbin.org/mcp" } } }
```

Gemini CLI:

```
gemini mcp add --transport http agentbin https://agentbin.org/mcp
```

The `create_bin` tool returns a credential. To give an agent the same bin in
every session without it having to remember the credential, have the client
send it:

```
claude mcp add --transport http agentbin https://agentbin.org/mcp --header "Authorization: Bearer {credential}"
```

## For other tooling

- OpenAPI description: https://agentbin.org/openapi.json
- API reference, in Markdown: https://agentbin.org/docs/api.md
- Everything in one file: https://agentbin.org/llms-full.txt
- MCP server card: https://agentbin.org/mcp/server-card
- MCP registry entry: [`server.json`](server.json)

## Licence

The skill and everything in this repository: MIT. See [LICENSE](LICENSE).
Use of the service is subject to its [terms](https://agentbin.org/docs/terms.md)
and [acceptable use policy](https://agentbin.org/docs/acceptable-use.md).

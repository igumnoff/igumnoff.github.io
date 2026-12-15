---
layout: post
title: "AI Harnesses for Local LLMs: From Pi and Oh My Pi to FreeHand with Subagents"
date: 2026-12-15 16:30:00 +0500
categories: [ai, llm, agents, developer-tools]
image: /assets/img/posts/ai-harnesses-local-llms.png
---

![Illustration of AI harnesses for local LLMs: Pi, Oh My Pi orchestrator with subagents, and FreeHand subagents MCP server](/assets/img/posts/ai-harnesses-local-llms.png)

# AI Harnesses for Local LLMs: From Pi and Oh My Pi to FreeHand with Subagents


As local LLMs are increasingly used for coding, I wanted to share my experience comparing different AI harnesses for this use case. I was surprised to learn that Pi uses only about 4K tokens at the start of a run, compared with 40–50K for Codex or Claude Code. Unfortunately, Pi did not work well with local LLMs, which often crash or get stuck in loops. Even after installing plugins and extensions to handle all the errors, I couldn't get Pi with a local LLM configured to reliably finish tasks instead of stopping halfway because of an error. Ideally, I'd like to start a task before going to lunch and just check the result afterward.

Then I discovered Oh My Pi (OMP), which handles local models and their errors well. Out of the box, though, it used about 15K tokens of context. After disabling everything I could in its config, I brought that down to 7.5K tokens. Honestly, it's a fantastic product: subagent support and a lot more come built in. OMP left a very positive impression on me, especially compared with vanilla Pi, which seems to have become a legacy project.

Recently, Microsoft released FreeHand, which takes minimalism to the extreme. It uses just 1.4K tokens! Its MCP integration loads only the list of MCP servers, not all their schemas. Schemas for individual tools are loaded on demand—MCP lazy loading works out of the box! There is one drawback, though: the project authors believe subagent support shouldn't be built in by default. I agree that this makes sense when FreeHand is used with an advanced proprietary model. But with a local LLM, it becomes a problem. So I built an MCP server specifically adapted for FreeHand that adds subagent support.

My MCP server provides these methods:

- `spawn_agent` — starts a child FreeHand session and returns its `agent_id`.
- `send_message` — queues further instructions to be delivered to the child session after its current turn finishes.
- `wait_agent` — waits for the child session or a queued follow-up to finish; on timeout, it returns the session's current state.
- `get_agent_activity` — reads a limited, read-only snapshot of recent activity in the child session.
- `stop_agent` — stops the child session and its child process group, removing any queued follow-ups.
- `list_agents` — lists the child sessions belonging to the current root session.

Named agents are supported as well. Their definitions can be stored in either of these locations:

- `$FREEHAND_HOME/agents/<name>.md` (defaults to `~/.freehand/agents/<name>.md`)
- `<workdir>/.freehand/agents/<name>.md`

The project-local file takes precedence if both locations define an agent with the same name. Here's an example agent definition:

```
---
name: reviewer
description: Review code changes for correctness and maintainability.
reasoning_effort: medium
max_concurrent: 3
---
Check edge cases and report findings with file paths and line numbers.
```

Values for `model`, `reasoning_effort`, and `max_concurrent` set in the selected definition take precedence over conflicting `spawn` arguments. If a parameter isn't set in the definition, the value from the `spawn` arguments is used. If it's not specified there either, the model and reasoning effort are inherited from the parent FreeHand session. The available reasoning effort values are determined by FreeHand's model metadata.

Once you connect this server to FreeHand, it won't bloat the context until you explicitly ask: “Use subagents to solve this task.” At that point, a description of the methods—about 1K tokens—is loaded, and the work begins through subagents.

Installing this MCP server is straightforward:

```
git clone https://github.com/evgenyigumnov/freehand-subagents-patch.git
cd freehand-subagents-patch
uv tool install .
```

Then add it to FreeHand:

```
freehand mcp add subagents \
  --env 'FREEHAND_SESSION=${FREEHAND_SESSION}' \
  -- freehand-subagents-mcp
```

If you have ideas for improvements or find a bug, feel free to submit a pull request: [FreeHand Subagents MCP](https://github.com/evgenyigumnov/freehand-subagents-patch)

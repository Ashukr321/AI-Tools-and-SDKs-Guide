# Claude Agent SDK

**Maker:** Anthropic
**Link:** https://docs.claude.com/en/api/agent-sdk

A developer SDK for building custom autonomous agents on Claude — the same underlying
engine that powers Claude Code, exposed for your own tools and workflows.

## Key features
- Built-in file, shell, and web tools plus custom tool definitions
- Subagents, hooks, and permission modes for controlling agent behavior
- MCP support to plug in external data sources/tools

## Language support
TypeScript/JavaScript, Python.

## Best for
Developers building their own coding agent, ops bot, or task-automation agent on Claude.

## Code sample (Python)
```python
from anthropic import Anthropic

client = Anthropic()  # reads ANTHROPIC_API_KEY from env

response = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Summarize this repo's README in 3 bullets."}],
)
print(response.content[0].text)
```

## Code sample (TypeScript)
```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic(); // reads ANTHROPIC_API_KEY from env

const response = await client.messages.create({
  model: "claude-sonnet-4-5",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Summarize this repo's README in 3 bullets." }],
});
console.log(response.content[0].text);
```

---
_Last verified: 2026-09-07_

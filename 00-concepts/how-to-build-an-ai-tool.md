# How to Build Your Own AI Tool

At its core, an AI tool = **a model** (via API/SDK) + **a product layer** (UI/logic) around it.

## Steps
1. **Pick a model/API** — e.g. Anthropic (Claude) API, OpenAI API, Google Gemini API. This is
   what does the actual generation/reasoning.
2. **Get an SDK or use the raw HTTP API** — install the provider's SDK
   (`pip install anthropic` / `npm install openai`) so you don't hand-write HTTP requests.
3. **Design the product layer** — decide what the tool actually does: a chatbot, an image
   generator, a coding assistant, an automation bot. This is the part that makes it a "tool"
   instead of a bare API call.
4. **Build the interface** — a web/mobile UI, a CLI, or an integration into an existing app
   (Slack bot, browser extension, VS Code extension, etc.).
5. **Add tool use / RAG if needed** — let the model call functions (search, database, code
   execution) or ground answers in your own documents for accuracy.
6. **Ship and iterate** — deploy behind an API key, monitor usage/cost, refine prompts.

## Minimal example (pseudocode)
```
client = Anthropic(api_key=...)
response = client.messages.create(model="claude-...", messages=[{"role": "user", "content": prompt}])
show(response.content)
```
That's the whole "engine." Everything else (UI, auth, history, billing) is the product layer
that turns it into a tool.

See [what-is-an-sdk.md](what-is-an-sdk.md) and [../12-sdks](../12-sdks) for SDK options.

# What is an SDK?

**SDK = Software Development Kit.**

A collection of code libraries, docs, and utilities that a company/platform provides so
developers can build their *own* applications on top of an AI model — a ready-made toolbox
instead of writing the plumbing (HTTP calls, auth, streaming, retries) from scratch.

**Example:** the OpenAI SDK, Anthropic (Claude) API/SDK, Claude Agent SDK.

## What it gives you
- A typed client for calling the model (`chat.completions.create(...)`, `messages.create(...)`)
- Streaming responses, error handling, retries built in
- Helpers for tool use / function calling, file uploads, embeddings, etc.

## Who uses it
Developers building a product — a chatbot in their own app, an AI feature in their SaaS, an
autonomous agent — not end users.

See [12-sdks](../12-sdks) for real SDK examples and [how-to-build-an-ai-tool.md](how-to-build-an-ai-tool.md).

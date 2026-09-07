# Which SDK Should I Pick?

| SDK | Pick it if... |
| --- | --- |
| [Claude Agent SDK](claude-agent-sdk.md) | You're building an agent with file/shell/tool access, not just a chat call |
| [OpenAI SDK](openai-sdk.md) | You need the widest range of endpoints (chat, image, audio, embeddings) in one client |
| [Google Gen AI SDK](google-genai-sdk.md) | You need multimodal input (image/audio/video) or a generous free tier to prototype |

**Rule of thumb:** all three follow the same shape (`create a client` → `send messages` →
`read the response`). Pick based on which model family fits your task and budget — the SDK
itself is a thin, similar wrapper in each case.

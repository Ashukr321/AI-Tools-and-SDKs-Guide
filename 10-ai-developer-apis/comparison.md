# Which AI Developer API Should I Pick?

| API | Pick it if... |
| --- | --- |
| [OpenAI API](openai-api.md) | You want the widest model/tool selection (chat, image, audio, embeddings) in one place |
| [Anthropic (Claude) API](anthropic-api.md) | You need long-context reasoning, tool use, or prompt caching for cost control |
| [Gemini API](gemini-api.md) | You need native multimodal input or Google Search grounding, with a generous free tier |

**Rule of thumb:** all three cover chat + tool calling; differences come down to context
length, multimodal handling, and free-tier generosity. Prototype cheaply on Gemini's free
tier, use Claude for long/complex reasoning tasks, use OpenAI for the broadest tool ecosystem.

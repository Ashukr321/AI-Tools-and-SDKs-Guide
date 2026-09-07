# Google Gen AI SDK

**Maker:** Google
**Link:** https://ai.google.dev/gemini-api/docs/sdks

Official client libraries for calling the Gemini API from application code (works against both
Google AI Studio and Vertex AI endpoints).

## Key features
- Typed client for text, image, audio, and video input
- Streaming responses, function calling, and file upload helpers
- Official libraries for Python, Node.js/TypeScript, Go, and Java

## Code sample (Python)
```python
from google import genai

client = genai.Client()  # reads GEMINI_API_KEY from env

response = client.models.generate_content(
    model="gemini-2.5-flash",
    contents="Summarize this repo's README in 3 bullets.",
)
print(response.text)
```

## Best for
Any application code that needs to call Gemini models, especially multimodal input.

---
_Last verified: 2026-09-07_

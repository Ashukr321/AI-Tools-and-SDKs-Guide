# OpenAI SDK

**Maker:** OpenAI
**Link:** https://github.com/openai/openai-python

Official client libraries for calling the OpenAI API from application code, without hand-rolling
HTTP requests.

## Key features
- Typed request/response models, streaming support, automatic retries
- Covers chat, images, audio, embeddings, and the Assistants/Agents API
- Official libraries for Python and Node.js/TypeScript; community SDKs for other languages

## Best for
Any application code that needs to call GPT models, DALL·E, or Whisper directly.

## Code sample (Python)
```python
from openai import OpenAI

client = OpenAI()  # reads OPENAI_API_KEY from env

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Summarize this repo's README in 3 bullets."}],
)
print(response.choices[0].message.content)
```

## Code sample (Node.js)
```js
import OpenAI from "openai";

const client = new OpenAI(); // reads OPENAI_API_KEY from env

const response = await client.chat.completions.create({
  model: "gpt-4o",
  messages: [{ role: "user", content: "Summarize this repo's README in 3 bullets." }],
});
console.log(response.choices[0].message.content);
```

---
_Last verified: 2026-09-07_

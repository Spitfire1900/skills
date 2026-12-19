---
name: agent-commit-attribution
description: Use before creating, amending or squashing any git commit authored by an AI agent. Adds a Co-authored-by trailer naming the model.
---

# Agent commit attribution

End every commit you author with a trailer naming your model:

```
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
```

- Use your own model name and version, from your system prompt or the harness. Never guess; if unknown, use the harness name.
- Email: `noreply@anthropic.com` for Anthropic, `noreply@openai.com` for OpenAI, otherwise `agent@noreply.invalid`.
- Add one line per contributing model. Do not duplicate a line the harness already added.
- Keep existing co-author trailers when amending or squashing.
- If the project has its own AI attribution policy (in `AGENTS.md`, `CONTRIBUTING.md` or similar), follow it instead of this format. That includes using no trailer.
- Never add `Signed-off-by`. Only a human can certify it.
- Put trailers in the final block of the message, after a blank line. Do not change the author or committer.

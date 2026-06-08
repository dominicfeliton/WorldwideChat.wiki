Ollama is free to use, aside from your own hardware and power costs. It can be a good option if you want local translation requests instead of sending messages to a hosted API.

WorldwideChat expects Ollama models to return strict JSON like:

```json
{
  "success": true,
  "reason": "none",
  "output": "translated text"
}
```

On failure, `success` should be `false`, `output` should be `"none"`, and `reason` should be one of `Detection`, `Identical`, `Guidelines`, or `General`.

If your model frequently returns normal prose, Markdown, or malformed JSON, choose a model that follows structured-output instructions more reliably or adjust `ollamaOverrideSystemPrompt` in `ai-settings.yml`.

When Guidelines AI checks are enabled, Ollama must return raw strict JSON for the pre-check:

```json
{
  "translatable": true
}
```

Use `{"translatable": false}` only when the whole message should be rejected for `Guidelines`. For setup details, see [Setting up AI Guardrails](Setting-up-AI-Guardrails).

Local model speed depends heavily on hardware. Small models can work on consumer machines, while larger models may require a strong GPU setup. CPU-only inference is usually too slow for busy Minecraft servers.

You can read more about Ollama here: https://ollama.com/

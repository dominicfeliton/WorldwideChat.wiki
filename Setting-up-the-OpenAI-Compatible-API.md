OpenAI Compatible is a WorldwideChat translator for providers that implement an OpenAI-style HTTP API and can return structured JSON.

Use this when you want to connect WorldwideChat to a third-party hosted model, a proxy, or another OpenAI-compatible endpoint instead of the built-in ChatGPT provider.

## Requirements

Your provider must support:

- An OpenAI-compatible request shape for either a responses-style endpoint or a chat-completions-style endpoint.
- Bearer-token authentication with an API key.
- Reliable strict JSON output matching WorldwideChat's translation schema.

WorldwideChat expects translation responses like:

```json
{
  "success": true,
  "translation": "translated text",
  "reason": "none"
}
```

On failure, `success` should be `false`, `translation` should be `"none"`, and `reason` should be one of `Detection`, `Identical`, `Guidelines`, or `General`.

## Enabling OpenAI Compatible in WorldwideChat

You can configure this provider from `/wwcc`, or edit `config.yml` manually:

```yaml
Translator:
  useOpenAICompatible: true
  openAICompatibleAPIKey: your_provider_key_here
  openAICompatibleURL: https://your-provider.example/v1/responses
  openAICompatibleModel: google/translategemma-4b-it
```

`openAICompatibleURL` must be the full API endpoint URL, not only the provider base URL. For example, use a full path such as `/v1/responses` or `/v1/chat/completions`, depending on what your provider supports.

The default OpenAI Compatible model is Google's TranslateGemma model: https://huggingface.co/google/translategemma-4b-it.

Make sure `useOpenAICompatible` is the only translator set to `true`. Multiple translators cannot be enabled at the same time.

Restart your Minecraft server or reload WorldwideChat after changing the file.

## Optional Guidelines AI Checks

OpenAI Compatible can also be used with Guidelines AI checks. Guidelines AI is shared by ChatGPT, OpenAI Compatible, and Ollama; this section covers the OpenAI Compatible configuration path:

```yaml
Translator:
  enableGuidelinesAIChecks: false
  guidelinesAIModel: gpt-5.4-mini
```

If `guidelinesAIModel` is cleared from `/wwcc`, WorldwideChat falls back to the active OpenAI Compatible model.

For the full guardrails setup guide, see [Setting up AI Guardrails](Setting-up-AI-Guardrails).

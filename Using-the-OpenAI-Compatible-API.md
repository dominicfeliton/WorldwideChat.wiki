OpenAI Compatible behaves like the ChatGPT translator inside WorldwideChat, but the endpoint, model, and API key come from your configured provider.

Use this provider when:

- You already run an OpenAI-compatible gateway.
- You want to use a non-OpenAI hosted model.
- You want one endpoint for multiple model providers.
- Your provider can reliably return WorldwideChat's strict JSON translation schema.

## Choosing an Endpoint

`openAICompatibleURL` must point to the full endpoint:

```yaml
openAICompatibleURL: https://your-provider.example/v1/responses
```

WorldwideChat detects responses-style URLs ending in `/responses`; otherwise it sends a chat-completions-style request. If your provider documents a specific endpoint, use that exact endpoint.

## Choosing a Model

Set `openAICompatibleModel` to the provider's model name. The default is Google's TranslateGemma model: https://huggingface.co/google/translategemma-4b-it.

```yaml
openAICompatibleModel: google/translategemma-4b-it
```

The model must follow instructions well enough to return strict JSON. If translations fail with malformed-response errors, use a stronger model or adjust `openAICompatibleOverrideSystemPrompt` in `ai-settings.yml`.

## Prompt Customization

OpenAI Compatible uses these `ai-settings.yml` entries:

- `guardrailsOverridePrompt`
- `openAICompatibleOverrideSystemPrompt`
- `guidelinesAIOverridePrompt`, when Guidelines AI checks are enabled

Leave override values as `{default}` unless your provider needs more explicit formatting instructions.

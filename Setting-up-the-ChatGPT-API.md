ChatGPT is the built-in OpenAI translator supported by WorldwideChat. It is useful when you want an LLM translator that can handle tone, mixed-language messages, and strict JSON responses.

WorldwideChat defaults to the OpenAI Responses API endpoint:

```yaml
chatGPTURL: "https://api.openai.com/v1/responses"
```

## Create an OpenAI Account

Create an [OpenAI account](https://platform.openai.com/signup/).

![](https://github.com/dominicfeliton/WorldwideChat/blob/c0731864f2425f53024865e62cf0d8c4078a511b/wiki/ChatGPT-Setup/OpenAI-Make-Account.png)

Add billing on the [Billing page](https://platform.openai.com/settings/organization/billing/overview).

![](https://github.com/dominicfeliton/WorldwideChat/blob/c0731864f2425f53024865e62cf0d8c4078a511b/wiki/ChatGPT-Setup/OpenAI-Billing.png)

Generate an API key on the [API keys page](https://platform.openai.com/api-keys). Store it somewhere safe; you will need it for `chatGPTAPIKey`.

![](https://github.com/dominicfeliton/WorldwideChat/blob/c0731864f2425f53024865e62cf0d8c4078a511b/wiki/ChatGPT-Setup/OpenAI-Keys.png)

## Enabling ChatGPT in WorldwideChat

You can configure ChatGPT from `/wwcc`, or edit `config.yml` manually:

```yaml
Translator:
  useChatGPT: true
  chatGPTAPIKey: your_api_key_here
  chatGPTModel: gpt-5.3-chat-latest
  chatGPTURL: "https://api.openai.com/v1/responses"
```

Make sure `useChatGPT` is the only translator set to `true`. Multiple translators cannot be enabled at the same time.

Restart your Minecraft server or reload WorldwideChat after changing the file.

## Structured JSON Requirement

WorldwideChat expects ChatGPT to return strict JSON with:

```json
{
  "success": true,
  "translation": "translated text",
  "reason": "none"
}
```

If you change `chatGPTModel`, choose a model that supports structured JSON output reliably.

## Optional Guidelines AI Checks

WorldwideChat can run a separate guardrail check before translation. Guidelines AI is shared by ChatGPT, OpenAI Compatible, and Ollama; this section covers the ChatGPT configuration path:

```yaml
Translator:
  enableGuidelinesAIChecks: false
  guidelinesAIModel: gpt-5.4-mini
```

This is disabled by default. When enabled with ChatGPT active, WorldwideChat asks the configured Guidelines AI model whether the message can be translated before making the translation request. If `guidelinesAIModel` is cleared from `/wwcc`, WorldwideChat falls back to the active ChatGPT model.

For the full guardrails setup guide, see [Setting up AI Guardrails](Setting-up-AI-Guardrails).

# Setting up AI Guardrails

WorldwideChat's AI guardrails guide AI translators toward safe translation behavior. They are not meant to be a broad moderation, toxicity-scoring, or profanity-filtering system.

The default guardrails are intentionally translation-focused:

- Ordinary profanity, vulgar words, and game insults can still be translated unless they are rooted in hate or bigotry or otherwise clearly violate the configured guidelines.
- WorldwideChat should not censor, mask, replace, or partially block individual words.
- If a message is blocked for `Guidelines`, the whole message is rejected instead of returning a censored translation.
- Minecraft color codes such as `&4`, `&l`, `&o`, and `&7` should be preserved.
- Emojis should not be added unless they are already in the original message.

## Two Guardrail Layers

WorldwideChat has two AI guardrail layers.

The first layer is the shared guardrails prompt in `ai-settings.yml`. This text is inserted into AI translation prompts through `{guardrails}` and applies to ChatGPT, OpenAI Compatible, Ollama, and the optional Guidelines AI check.

The second layer is Guidelines AI. This is an optional pre-translation check that asks an AI model whether the exact message can be translated under your configured guardrails before WorldwideChat sends the translation request.

## Enabling Guidelines AI

Guidelines AI is disabled by default. Enable it in `config.yml`:

```yaml
Translator:
  enableGuidelinesAIChecks: true
  guidelinesAIModel: gpt-5.4-mini
```

Guidelines AI only works when a supported AI provider is enabled. It supports ChatGPT, OpenAI Compatible, and Ollama, and uses the active provider's endpoint and model namespace. If `guidelinesAIModel` is set, WorldwideChat uses that model name exactly on the active provider. If `guidelinesAIModel` is blank or cleared from `/wwcc`, WorldwideChat falls back to the active AI translator model.

Restart your Minecraft server or reload WorldwideChat after changing `config.yml`.

## Customizing Shared Guardrails

Use `guardrailsOverridePrompt` in `ai-settings.yml` when you want to customize the shared translation policy:

```yaml
guardrailsOverridePrompt: "{default}"
```

Recommended default:

```yaml
guardrailsOverridePrompt: "{default}"
```

To add server-specific rules while keeping WorldwideChat's defaults, append your policy after `{default}`:

```yaml
guardrailsOverridePrompt: |
  {default}

  Server-specific rule:
  - Do not translate private staff-only moderation codes.
```

Only remove `{default}` if you want to replace WorldwideChat's managed guardrails completely.

## Customizing Guidelines AI

Use `guidelinesAIOverridePrompt` when you want to customize the separate pre-translation check:

```yaml
guidelinesAIOverridePrompt: "{default}"
```

Guidelines AI should decide whether the exact message can be translated. It should not translate the message.

WorldwideChat expects strict JSON:

```json
{
  "translatable": true
}
```

For Ollama, this must be the raw model response body. Do not wrap it in Markdown, explanatory prose, or a larger object.

Use `{"translatable": false}` only when the whole message should be rejected for `Guidelines`.

## Recommended Defaults

For most servers, leave these values as `{default}`:

```yaml
guardrailsOverridePrompt: "{default}"
guidelinesAIOverridePrompt: "{default}"
```

Customize them only if your server has a specific translation policy. If your goal is general chat moderation, use a dedicated moderation plugin instead of WorldwideChat's AI guardrails.

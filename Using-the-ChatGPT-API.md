ChatGPT does not have a fixed language list in the same way traditional translation APIs do. WorldwideChat exposes the AI language list configured in `ai-settings.yml`, and the model's real quality may vary by language.

ChatGPT is best suited for servers that want tone-aware translations, mixed-language message handling, and the option to customize translation prompts. WorldwideChat uses strict JSON response parsing so translation failures can be reported as `Detection`, `Identical`, `Guidelines`, or `General` instead of silently returning bad output.

Pricing for OpenAI models is available here: https://openai.com/api/pricing/.

If you want lower cost, choose a cheaper model in `Translator.chatGPTModel`, but make sure it still supports the structured JSON output WorldwideChat requires.

Prompt customization lives in `ai-settings.yml`:

- `guardrailsOverridePrompt` changes shared translation guardrails.
- `chatGPTOverrideSystemPrompt` changes the ChatGPT translation prompt.
- `guidelinesAIOverridePrompt` changes the optional Guidelines AI check.

Leave override values as `{default}` unless you have a specific policy or style you want to add.

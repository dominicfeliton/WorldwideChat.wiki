Ollama lets you run a local or self-hosted LLM translator for WorldwideChat. This is useful for privacy-focused servers, offline/local deployments, or servers that already have hardware for local inference.

WorldwideChat defaults to:

```yaml
ollamaModel: hf.co/google/translategemma-4b-it
```

The model you choose must reliably return strict JSON. General chat models may translate well but still fail if they do not follow the required JSON response format.

## Install Ollama

Follow the Ollama installation guide for your platform:

**Windows**

- https://github.com/ollama/ollama/tree/main/docs/windows.md

**Linux**

- https://github.com/ollama/ollama/tree/main/docs/linux.md

**macOS**

- Install Homebrew from https://brew.sh/
- Install Ollama with `brew install ollama`

## Start Ollama and Pull a Model

Start Ollama:

```bash
ollama serve
```

Pull the model you want to use. The default model is Google's TranslateGemma model: https://huggingface.co/google/translategemma-4b-it.

```bash
ollama pull hf.co/google/translategemma-4b-it
```

You only need to pull a model once. If you choose a different model, use that model name for `ollamaModel`.

![](https://github.com/dominicfeliton/WorldwideChat/blob/c0731864f2425f53024865e62cf0d8c4078a511b/wiki/Ollama-Setup/Ollama-Pull.png)

Ollama's default local URL is:

```text
http://localhost:11434
```

Make sure the URL includes `http://`.

## Enabling Ollama in WorldwideChat

You can configure Ollama from `/wwcc`, or edit `config.yml` manually:

```yaml
Translator:
  useOllama: true
  ollamaURL: http://localhost:11434
  ollamaModel: hf.co/google/translategemma-4b-it
```

Make sure `useOllama` is the only translator set to `true`. Multiple translators cannot be enabled at the same time.

Restart your Minecraft server or reload WorldwideChat after changing the file.

## Optional Guidelines AI Checks

Ollama can also run the optional Guidelines AI pre-check before translation:

```yaml
Translator:
  enableGuidelinesAIChecks: false
  guidelinesAIModel: gpt-5.4-mini
```

This is disabled by default. If `guidelinesAIModel` is cleared from `/wwcc`, WorldwideChat uses `ollamaModel`.

For the full guardrails setup guide, see [Setting up AI Guardrails](Setting-up-AI-Guardrails).

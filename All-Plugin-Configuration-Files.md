# Plugin Configuration Files (v1.50)

## `ai-settings.yml`

`ai-settings.yml` stores internal settings for LLM-powered translators, including ChatGPT, OpenAI Compatible, Ollama, and optional Guidelines AI prompts. An explanation for each option can be found on [Explained + Default ai-settings.yml](Default-Explained-ai‐settings.yml).

## `config.yml`

`config.yml` stores the main plugin settings. It controls storage, chat formatting, translator selection, rate limits, translation capacity, action-bar indicators, and GUI input behavior. An explanation for each option can be found on [Explained + Default config.yml](Default-Explained-config.yml).

## `blacklist.yml`

`blacklist.yml` is a simple list of words that, if detected in a translation, will be blocked by WorldwideChat. You can define this manually:

```yaml
bannedWords:
  - test
  - crap
  - hello
```

You can also manage the blacklist from `/wwcc`.

## `messages-XX.yml`

`messages-XX.yml` stores plugin messages for a single localization. `XX` is the language code selected by `General.pluginLang` in `config.yml`. An explanation for configurable options can be found on [Explained + Default messages-XX.yml](Default-Explained-messages‐XX.yml).

## `/data/`

### `${PLAYER_UUID}.yml`

Stores active player translation data when no external storage backend is enabled. This folder is not used for player data when SQL, PostgreSQL, or MongoDB storage is active.

## `/stats/`

### `${PLAYER_UUID}.yml`

Stores `/wwcs` statistics for players who have used WorldwideChat when no external storage backend is enabled. These files can be deleted and then reloaded if you want to clear local YAML stats. This folder is not used for player stats when SQL, PostgreSQL, or MongoDB storage is active.

## `/cache/`

### `${RANDOM_UUID}.yml`

Stores persistent cache entries when `Translator.enablePersistentCache` is set to `true` and no external storage backend is active. Cache entries can be cleared with `/wwcd cache clear`. This folder is not used for cache entries when SQL, PostgreSQL, or MongoDB storage is active.

## Storage Migrations

WorldwideChat normalizes SQL, PostgreSQL, and MongoDB storage automatically on startup. Use `/wwcd checkdb` to report the latest migration status. More details are available on [Storage and Migration Notes](Storage-and-Migration-Notes).
